### Usage
**Note:** If you are generating CPP code from the UML model, the model elements should be in a component, because the code generation runs only on components.

#### From Papyrus editor
1. Open a Class Diagram created under the root of your UML model in Papyrus
1. Right click on the blank area in the editor (this is equal to selecting the Model element) and select **Generate CPP code for selected UML model**

#### From xtuml editor
1. Use the [[UML-Integration]] to generate xtUMLrt model from UML
1. Open the xtUMLrt model (with Sample Reflective Ecore Editor)
1. Right click on any XTComponent and select **Generate CPP code for selected XTComponent**


### After the code generation

#### PingPong example model
If you have generated code from the [PingPong example UML model](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Test_Ping_Pong/model) you can follow these steps to build and run the generated cpp code:

1. The code snippets for the XTClasses will be generated into an `emdw-cpp-gen` folder next to the model file
1. The snippets can be copied to the prepared C++ project found in [`tests/Test_Ping_Pong`](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Test_Ping_Pong)
 * Insert the content of the generated files between the `// GENERATED CODE START` and `// GENERATED CODE END` comments of [`Ping.cc`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Test_Ping_Pong/src/Comp/Ping.cc), [`Ping.hh`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Test_Ping_Pong/src/Comp/Ping.hh), [`Pong.cc`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Test_Ping_Pong/src/Comp/Pong.cc) and [`Pong.hh`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Test_Ping_Pong/src/Comp/Pong.hh) in [`/Test_Ping_Pong/src/Comp`](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Test_Ping_Pong/src/Comp)
1. Delete the contents of the [`/Test_Ping_Pong/model/emdw-cpp-gen`](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Test_Ping_Pong/model/emdw-cpp-gen) directory if it exists.
 * It contains the generated code which can cause compile errors
1. Compile and run the code to see trace information on the standard output

#### Test_FSM example model
If you have generated code from a [single class containing a statemachine](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/com.incquerylabs.emdw.cpp.transformation.test/model/SimpleModelWithStateMachine) you can follow these steps to build and run the generated cpp code:

1. The code snippets for the XTClasses inside the XTComponent will be generated into an `emdw-cpp-gen` folder next to the model file
  * If the model is not in the workspace, a new project called `com.ericsson.emdw.cpp.generated.code` is created and the snippets are saved under a folder with the same name as the model file (e.g. `model.xtuml`)
1. The snippets can be copied to the prepared C++ project found in [`tests/Dummy_StateMachine`](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Dummy_StateMachine)
  * Insert the content of the generated files between the `// GENERATED CODE START` and `// GENERATED CODE END` comments of [`TEST.cc`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Dummy_StateMachine/Test_FSM/Main_Package/Test_Component/TEST.cc) and [`TEST.hh`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Dummy_StateMachine/Test_FSM/Main_Package/Test_Component/TEST.hh) in [`Test_FSM/Main_Package/Test_Component`](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Dummy_StateMachine/Test_FSM/Main_Package/Test_Component)
  * Note that you will have to edit [`Test_FSM.cc`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Dummy_StateMachine/Test_FSM/Test_FSM.cc) and [`Test_Package_decl.hh`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Dummy_StateMachine/Test_FSM/Main_Package/Test_Component/Test_Package_decl.hh) if your XTClass is not called `TEST`. Additionally you have to edit the namespaces and the fully qualified names if the class is not in the `::Test_FSM::Test_Component::Test_Package` namespace.
1. Compile and run the code to see trace information on the standard output

#### C++ settings on Windows
If you use Windows you need some extra settings to run C++ code:

1. Open project's Properties and Under C/C++ Build In the Tool Chain Editor setup the Current toolchain to Cygwin GCC.
1. Open run configuration and add PATH as an environment variable if it does not exist (if you have CUTE for testing you can copy this variable from the test configuration).
1. If you need to use the built project you also need to set dll instead of so as an Artifact extension (Project Properties --> C/C++ Build --> Settings --> Build Artifact).

### Example models
You can find a simple example that contains a single TEST class [here](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/com.incquerylabs.emdw.cpp.transformation.test/model/SimpleModelWithStateMachine).<br/>
You can find the PingPong example model [here](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Test_Ping_Pong/model).<br/>
You can find more example models [here](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/com.incquerylabs.emdw.cpp.transformation.test/model).