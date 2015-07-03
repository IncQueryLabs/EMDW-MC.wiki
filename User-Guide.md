### Prerequisites

If you haven't installed EMDW-MC into your Eclipse please follow the instructions from [here](https://github.com/IncQueryLabs/EMDW-MC/wiki/Getting-Started#installation-from-update-sites) 

# Opening models with Papyrus

## If you did not install CDT features

Papyrus has its own perspective defined for working with UML models. In the `Project explorer` related files of a given "model set" (files with same name as a UML model but using different extensions) are collapsed into a virtual element (the virtual element's name will be the same as contained elements'). You can open this virtual element like a directory to access the individual files. Note that double-clicking on any of these files will open the Papyrus editor, instead use the `Open` action from the local menu. Since the Model Compiler generates additional files with the same name as the UML model, these will also be put under the model set (`.xtuml`, `.trace` and `.cppmodel`).

## If you installed CDT features

In Papyrus perspective in the Project Explorer you will not see the model by default. Open **Customize View...** and check out **Di view** then you will see the original files (not the virtual element mentioned before).


# Invoking the code generation

The model compiler can be executed using the local menu of the Papyrus editor when the selection is a Model object. `Generate CPP code for selected UML model` entry. This just appears when right clicking in any diagram placed under the Model directly.

![Context menu](./images/codegenContextMenu.png)

This transforms the xtUML model to the CPPModel and generates the C++ code.

The following files/directories are generated:
 - .xtuml and .cppmodel with source model's name
 - directory for components
 - directory for packages in components
 - body (.cc) and header (.hh) files for classes into their owner component's/package's directory (please only use packages in components)

The followings are not generated yet:
 - body and header files for components and packages


## Troubleshooting

* In some cases, you may find that the xtUML model is not created or does not contain every information that you wanted to model in your UML model. This may be caused by not satisfying some of the assumed validation rules, as described on [[this page|Validation-Rules#uml]].
* The UML-to-xtUML transformation starts immediately after opening the Papyrus editor and modifications are mapped as they are made. However, you have to *save* your UML model in order to trigger the saving of the `.xtuml` file as well.
* In some cases, the C++ code generation may fail without writing anything on the disk or showing any errors. This may be caused by not satisfying some of the assumed validation rules, as described on [[this page|Validation-Rules#xtuml-common]]

## Known issues

* Exceptions on saving the UML model in Papyrus
  * Symptom: 

    ```
org.eclipse.emf.ecore.resource.Resource$IOWrappedException: The object 'A' is not contained in a resource.
Caused by: org.eclipse.emf.ecore.xmi.DanglingHREFException: The object 'A' is not contained in a resource.
    ```
  * Cause: Some UML elements that are not part of the model are transformed partially, see [#57](../../issues/57)
  * Solution: Ignore the error, the result of the save is still correct.
* Exception when running the C++ Code generation
  * Symptom: 
    
    ```
EMF-IncQuery encountered an error in processing the EMF model. This happened while trying to add the object: CPPFormalParameterImpl
!STACK 0 java.lang.IllegalStateException at org.eclipse.incquery.runtime.rete.tuple.MaskedTupleMemory.add(MaskedTupleMemory.java:80)
    ```
  * Cause: For some reason the parameters of operations invoke duplicate notification on the Rete network, see [#86](../../issues/86)
  * Solution: Ignore the error, the result of the code generation is still correct.

# Checking the generated code

The [[following|CPP-Code-Generation#after-the-code-generation]] page describes how you can use the generated code through several examples.

Sample model structure:

![Sample model structure](./images/sampleModelStructure.png)

Generated directories/files:
 - .\emdw-cpp-gen: main directory for the generated codes near the source model
 - .\emdw-cpp-gen\Comp: directory for uml component which name is "Comp"
 - .\emdw-cpp-gen\Comp\Package1: directory for uml package called "Package1"
 - .\emdw-cpp-gen\Comp\Package1\Ping.hh: header file for uml class called "Ping"
 - .\emdw-cpp-gen\Comp\Package1\Ping.cc: body file for uml class called "Ping"
 - .\emdw-cpp-gen\Comp\Package1\Pong.hh: header file for uml class called "Pong"
 - .\emdw-cpp-gen\Comp\Package1\Pong.cc: body file for uml class called "Pong"