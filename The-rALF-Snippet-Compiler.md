# Basic Concept
The Reduced ALF (rALF) snippet compiler is a component of the tool chain responsible for parsing, validating and processing UML models whose dynamic behavior is specified by rALF action code snippets.
As mentioned before, rALF snippets can be used to define the dynamic behavior of certain operations, or for example specify the entry and exit operations of UML States.

## rALF snippet processing
![Basic concept](./images/ralf_concept.png)

According to the figure above, rALF action code snippets are processed in the following way:

1. A rALF action code snippet is added to any Opaque Behavior or Opaque Expression 

2. The snippet is parsed and validated: Parsing results contain the abstract syntax tree (AST) of the given rALF snippet and any parsing/validation errors.

3. Based on the parsing results, the snippet compiler creates the actual C++ code snippets which will be used during code generation.
 
# Architectural Overview
![High-level architecture](./images/ralf_highlevel_arch.png)

As it can be seen on the figure above, the rALF workflow can be accessed via using the rALF generator API. This component uses numerous sub-components to provide an easy-to use interface for processing rALF snippets.
### Components
* **rALF Generator API**: Main API class of the rALF workflow. It uses a rALF parser to parse the specified rALF action code, and a rALF snippet compiler to create C++ snippets based on the parsed action code.
* **rALF Parser API**: API class that can be used to parse any given rALF action code snippet. It uses Xtext framework elements, and returns _ParsingResult_ objects. These parsing results contain the AST of the given rALF code fragment, and the parsing/validation errors as well.
* **rALF Snippet Compiler**: Component responsible for generating C++ snippets based on the parsing results. It uses the following sub-components. 
 * **UML Context Provider**: Component that is responsible for the UML context. The UML context contains any primitive and user defined UML types/signals/classes/associations of the given UML instance model. It also can fetch any operations and properties of a given Class, as well as to determine the type of the 'this' variable.
 * **UML Descriptor Factory**: UML descriptors map UML elements(Types, Operations, rALF variables...) to their corresponding CPP model counterparts, and create the string representations of these elements using C++ templates. 
 * **Snippet Model**: The C++ snippets created are stored in a hierarchical structure. This way, apart from the code itself, auxiliary information can be stored in each snippet as well.

### Plug-ins
* [com.incquerylabs.uml.ralf](https://github.com/IncQueryLabs/EMDW-Common/tree/master/plugins/com.incquerylabs.uml.ralf): Main plug-in of the rALF component. It specifies the rALF language using Xtext, defines an elaborate Type System using XSemantics, and also defines the main interfaces regarding UML context support. The snippet compiler relies on the rALF language model itself, and the IUMLContextProvider interface.

* [com.incquerylabs.uml.ralf.snippetcompiler](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.incquerylabs.uml.ralf.snippetcompiler): Plugin that contains the snippet compiler,and the generator API, which can be used to access the rALF processing workflow.

* [com.incquerylabs.emdw.cpp.common](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.incquerylabs.emdw.cpp.common): This plug-in contains descriptors, and their corresponding factories, as well as classes responsible for querying the C++ string representations of UML objects.

* [com.incquerylabs.emdw.snippet.model](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.incquerylabs.emdw.snippet.model): This plugin defines the snippet model, and also provide a simple snippet serializer class.

# Snippet model
![Snippet model](./images/ralf_snippetmodel.png)

The created C++ snippets are stored in the aforementioned snippet model. As displayed on the figure above, Snippets can form a hierarchical structure that contains the string representation of a C++ snippet. This is done, as this way each snippet model instance can also contain auxiliary information apart from the code itself.

In order to serialize these snippets, the ReducedAlfSnippetTemplateSerializer defined in the snippet.model plug-in can be used.

## Planned future auxiliary information
As mentioned before, the main reason behind the incorporation of the snippet model, is that this way snippets themselves can store important life cycle related information. In detail this will include dependency relations between UML elements and Snippets. This way if an UML model element is changed, only the snippets related to it will be re-generated.

# Input-Output Objects
## Input objects:

The snippet compiler defines the _visit(EObject o)_ dynamic dispatch method, which will accept any sub-tree of a rALF AST. Typically however, visit is used with a _Statements_ typed object as a parameter. This object servers as the root object of the rALF language model, thus this way the snippet compiler will process the entire rALF action code fragment.

## Output objects:

As mentioned before, the snippet compiler creates Snippet objects, which contain the created C++ code.

# Usage Example

The rALF snippet compiler can be accessed using the rALF generator API, however it must be instantiated before use. This can be done in the following way: (Examples shown here are implemented using the Xtend language)

```java
//Snippet compiler that creates a snippet template tree based on the parsed code
//It needs an UML valueDescriptor factory which is used for determining which CPP element can be traced 
//back to what UML element. It also need an UML context which will be used to determine the type of the 'this' object
val compiler = new ReducedAlfSnippetTemplateCompiler(new DummyUmlValueDescriptorFactory(), new SimpleUMLContextProvider())
```
Note, that the descriptor factory and UML context provider objects used in the example are mocked ones, do not use them in live code.

## Create snippet directly from action code

The recommended method for accessing the rALF snippet compiler is via the rALF generator API. This way, after the rALF action code is parsed, the generator checks for any parsing and validation errors before running the snippet generation.
```java
val input = '''Integer x = 1;'''
val parser = new ReducedAlfParser
val compiler = new ReducedAlfSnippetTemplateCompiler(new DummyUmlValueDescriptorFactory(), new SimpleUMLContextProvider())
val generator = new ReducedAlfGenerator
generator.createSnippet(input , parser , compiler)
```
As it can be seen on the code fragment above, firstly rALF parser, snippet compiler and generator objects are instantiated. After this, following the design pattern of dependency injection, the parser and snippet compiler objects are passed to the generator, which uses them to process the given input.

## Create snippet from parsing results:
It is also possible to generate C++ snippets from already-existing rALF parsing results:
```java
val input = '''Integer x = 1;'''
val parser = new ReducedAlfParser
val compiler = new ReducedAlfSnippetTemplateCompiler(new DummyUmlValueDescriptorFactory(), new SimpleUMLContextProvider())
val generator = new ReducedAlfGenerator
// Parse the action code
val result = parser.parse(input, context)
// Generate snippet from parsing results
val snippet = generator.createSnippet(result, compiler)
```
## Serializing snippets
In order to access the generated snippet in string format, the created snippets need to be serialized. This can be done in the following way:

```java
val serializer = new ReducedAlfSnippetTemplateSerializer
val serializedSnippet = serializer.serialize(snippet)
```

# Project Location
The snippet compiler project can be found in the EMDW-MC repository [here](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.incquerylabs.uml.ralf.snippetcompiler)