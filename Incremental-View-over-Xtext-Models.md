# View Model Generation with EMF-IncQuery Viewers

EMF-IncQuery includes a view generation component called [Viewers](https://wiki.eclipse.org/EMFIncQuery/UserDocumentation/IncQuery_Viewers), that is built up as an incremental, one-way synchronization transformation to a notation model, and various UI components (list, table or graph-based) that display this notation model automatically. The transformation itself is driven by a set of IncQuery patterns annotated with some specific annotations. This approach allows efficient updates in the user interface as the view generation transformation has very specific information about the changes in the model.

Generating views from Xtext-based models is different from other EMF-based models (e.g. UML models in Papyrus) for two reasons:

1. When a file is edited, a large part of the corresponding AST is be rebuilt, even on very small changes. This means, having a simple traceability model that tracks the instances of the AST using direct object references (like in case of [EMF-IncQuery Viewers](https://wiki.eclipse.org/EMFIncQuery/UserDocumentation/IncQuery_Viewers)) can be impractical, as the view model needs to be constantly updated for the newly created AST versions.
2. [Xtext best practices](http://www.slideshare.net/szarnekow/xtext-best-practices) suggest to split large models into multiple, smaller files. This modularizes the language, giving a better understanding of the models itself. Furthermore, it also provides performance benefits, as a dedicated index can be used to decide whether a cross-file reference can be resolved without opening and parsing the referenced files. However, from a view generation standpoint this is problematic, as relevant updates can happen in several different editors, thus different resources; in other words, EMF-based notifications can be incomplete.

These differences mean that the strategy used by IncQuery Viewers is not always the best way to provide views. In the following, we identify use cases, and outline possible solutions for the view generation problem. The cases differ on how the view models are constructed, and what events trigger their refresh.

# Building Views from the Currently Open Editor

One approach would be use an open Xtext-based editor as the context for the created view: model elements available from the current editor via references are considered, others not. This approach is useful for visualizations that rely on mostly the currently edited file, especially as it is possible to display information about the currently edited/selected part of the file as well. Furthermore, as we have an instance of the AST open, it can be reused via any EMF-based tool.

* *Strong points*:
 * IncQuery Viewers or other EMF-based view generation approaches can be reused.
 * View can react to changes in the editor as soon as its typed.
* *Known issues and limitations*:
 * _Theoretical_: how to handle changes in a file the currently file depends on? As the changes happen in a different editor (thus a different ResourceSet), EMF-based notifications from different files might be missing.
 * _Implementation level_: [Xtext sometimes turnes off EMF notifications](https://bugs.eclipse.org/bugs/show_bug.cgi?id=387119) for performance reasons. We are working on [a patch for this issue](https://github.com/ujhelyiz/xtext/tree/bug-387119), and are planning to contribute it to Xtext.
 * _Implementation level_: as the user enters text into the model, the model goes through a lot of inconsistent states, e.g. references cannot be resolved until their name is written down entirely. Furthermore, the update itself might require the change of multiple notifications, during which it makes no sense to update the graphical view. For this reason, the [IXtextDocument](http://download.eclipse.org/modeling/tmf/xtext/javadoc/2.8/org/eclipse/xtext/ui/editor/model/IXtextDocument.html) interface available for each Xtext editor allows to add an [IModelListener](http://download.eclipse.org/modeling/tmf/xtext/javadoc/2.8/org/eclipse/xtext/ui/editor/model/IXtextModelListener.html) instance that is called when all changes related to the latest edit have been completed.

As an example for this kinds of view models, consider the *Outline* or *Properties* views available for Eclipse editors: they display information about the currently opened or selected elements, but do not traverse the model into other files, thus avoiding the pitfalls of this approach while still providing useful information during editing.

# Building Views from the Entire Model
If a model is split up into separate files, it makes also sense to provide view models that display the _global status_ of the model, such as the call hierarchy between the elements. Xtext uses a builder component that makes an index up-to-date with the models with qualified names, type and possibly other, language-specific information available without the need to for the files themselves being opened.

* *Strong points*
  * Possible to provide a consistent view from a model split into multiple files.
  * If the information stored in the Xtext index is enough, no Resources are to be loaded to display/update the view model.
* *Known issues and limitations*
  * _Theoretical_: it is not possible to incorporate the currently opened editor contents without them being saved, as unsaved changes are not propagated between files in Xtext, thus they might be inconsistent with each other.
  * _Implementation_: the Xtext Index does not contain all elements from the model, only ones that can be referenced from other files via a qualified name. This can only be changed by the language developer itself.
  * _Implementation_: approaches that traverse the AST are not really applicable without loading the entire model.

The various *Open*  functionalities, like the *Open Type*, in the JDT rely on a similar indexed approach to keep its content up-to-date and easily accessible. Similarly, this indexed model is used to display *Call hierarchy*.

## Event-Driven Programming over Xtext Models

The following figure describes the internal data model of the Xtext index:

![Xtext Index Structure](./images/XtextIndexDiagram.png)

The Manager is the top level component of the index, that stores _resource descriptions_, representing files. A resource description exports a set of _object descriptions_ that describe objects that can be referenced from another file using a _Qualified name_. Furthermore, it contains _Reference Descriptions_ to describe all elements that are imported/referenced from another resource.

The _EObjectDescription_ instances do not contain any direct references to the EObject instance it was created from; but it contains enough information to resolve from the resource if required. It is also possible to store language-specific information in the userData field, but there is no language-independent way to process this information. If some additional information not stored in the index is required, the backing resource needs to be resolved, and the results processed. This is in line with the indexing mechanism of JDT, where the Java Object Model contains the high level structure of the Java files; and an AST can be parsed by opening the backing model.

### Event Handling
It is also possible to get notifications from index changes, where a change event can be described using the following interfaces:

```Java
	/**
	 * A delta describing the differences between two versions of the same {@link IResourceDescription}. Instances have
	 * to follow the rule :
	 * <p>
	 * <code>getNew()==null || getOld()==null || getOld().getURI().equals(getNew().getURI())</code>
	 * </p>
	 * and
	 * <p>
	 * <code>getNew()!=getOld()</code>
	 * </p>
	 *
	 */
	interface Delta {
		/**
		 *@return the uri for the resource description delta.
		 */
		URI getUri();
		/**
		 * @return the old resource description, or null if the change is an addition
		 */
		IResourceDescription getOld();

		/**
		 * @return the new resource description, or null if the change is a deletion
		 */
		IResourceDescription getNew();

		/**
		 * @return whether there are differences between the old and the new resource description.
		 */
		boolean haveEObjectDescriptionsChanged();

	}

	interface Event {

		/**
		 * @return the list of changes. It is never <code>null</code> but may be empty.
		 */
		ImmutableList<Delta> getDeltas();
	}
```

To summarize, a change _Event_ contains a list of _Delta_ instances, while a _Delta_ describes all changes in a single resource. It has the old and new version of the _Resource Description_, so it is possible to calculate a change from it. However, it is important to note that it is not possible to resolve the references for the old version, as the old version of the backing resource is not available anymore. In other words, the event handler has to make sure the traceability information are keyed using the contents of the index instead of the AST of the language.

### Processing Xtext Index Events using EVM

The [Github repository incquery-evm-xtext](https://github.com/IncQueryLabs/incquery-evm-xtext) contains a prototype integration of the event-driven virtual machine (EVM) used by EMF-IncQuery and VIATRA that uses the Xtext index as an event source.

Considering the various aspects, we have identified two event models using the Xtext index:
# The Xtext index contains all information required for the view definition (e.g. we want to list all classes inferred from Xbase languages), the Xtext index events contain enough information, and the view can be defined easily. For this to work, we have to react to _object change events_.
# The view uses additional information information only available in the abstract syntax tree, but we want to update the view if the model changes. By receiving notification for _resource change events_, it is possible to limit what part of our model needs to be updated.


An important aspect of EVM is that it separates _event receiving_ and _event handling_, thus it is possible to only fire transformation rules when the input model is in a consistent state (e.g. in case of Xtext, the Xtext builder is not running, or manual updates).

#### Example: Logger
First of all, a [logger example](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/XtextIndexLoggerApplication.xtend) was created that prints out every model change automatically

An example for defining a rule that reacts to _resource change events_ can be done as follows by printing the change to the standard output:
```xtend
resourceRule.action(XtextIndexActivationState.APPEARED) [
    println("Resource appeared: " + it.URI)
].action(XtextIndexActivationState.UPDATED) [
    println("Resource updated: " + it.URI)
].action(XtextIndexActivationState.DISAPPEARED) [
    println("Resource disappeared: " + it.URI)
].build
```

A similar example for a rule that reacts to _object change events_ (note that each lambda has now two parameters):

```xtend
objectRule.action(XtextIndexActivationState.APPEARED) [resource, object |
    println('''«object.EClass.name» «object.name» appeared in «resource.URI»''')
].action(XtextIndexActivationState.UPDATED) [resource, object |
    println('''«object.EClass.name» «object.name» appeared in «resource.URI»''')
].action(XtextIndexActivationState.DISAPPEARED) [resource, object |
    println('''«object.EClass.name» «object.name» appeared in «resource.URI»''')
].build
```

#### Example: JVM Types Demonstrator

A more complex example is used to update [a JFace Viewer](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/XtendClassContentProvider.xtend) in case of the Xtext Index changed. This example uses two more aspects of EVM:

# An event filter is defined that filters notifications where the modified _Object Description_ is not of a selected _EClass_ ([see line 40-41](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/XtendClassContentProvider.xtend#L40)).
# To make sure the user interface is updated correctly in the user interface thread, the rules use ```Display#syncExec``` to switch threads ([see line 58](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/XtendClassContentProvider.xtend#L58) and [line 62](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/XtendClassContentProvider.xtend#L62)).

The following screenshot describes how this view looks like:

![JVM Types Demo](./images/xtext-evm-jvm-types-demo.png)

It is important to note that the view contains very limited domain specific information: it only features information that is directly available in the Xtext index (qualified name, type and location); but it does not require opening the files themselves, thus provide quick updates.
