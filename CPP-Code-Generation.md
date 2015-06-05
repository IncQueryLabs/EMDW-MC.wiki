### Usage
**Note:** If you are generating CPP code from the UML model, the model elements should be in a component, because the codegeneration runs only on components.

#### From Papyrus editor
1. Open the UML diagram in papyrus
1. Right click on the blank area in the editor and select **Generate CPP code for selected UML model**

#### From xtuml editor
1. Use the [[UML-Integration]] to generate xtUMLrt model from UML
1. Open the xtUMLrt model (with Sample Reflective Ecore Editor)
1. Right click on any XTComponent and select **Generate CPP code for selected XTComponent**


### After the code generation
1. The code snippets for the XTClasses inside the XTComponent will be generated into an `emdw-cpp-gen` folder next to the model file
  * If the model is not in the workspace, a new project called `com.ericsson.emdw.cpp.generated.code` is created and the snippets are saved under a folder with the same name as the model file (e.g. `model.xtuml`)
1. The snippets can be copied to the prepared C++ project found in [`tests/Dummy_StateMachine`](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Dummy_StateMachine)
  * Insert the content of the generated files between the `// GENERATED CODE START` and `// GENERATED CODE END` comments of [`TEST.cc`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Dummy_StateMachine/Test_FSM/Main_Package/Test_Component/TEST.cc) and [`TEST.hh`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Dummy_StateMachine/Test_FSM/Main_Package/Test_Component/TEST.hh) in [`Test_FSM/Main_Package/Test_Component`](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/Dummy_StateMachine/Test_FSM/Main_Package/Test_Component)
  * Note that you will have to edit [`Test_FSM.cc`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Dummy_StateMachine/Test_FSM/Test_FSM.cc) and [`Test_Package_decl.hh`](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/Dummy_StateMachine/Test_FSM/Main_Package/Test_Component/Test_Package_decl.hh) if your XTClass is not called `TEST`
1. Compile and run the code to see trace information on the standard output

### Example model
You can find a simple example that contains a single TEST class [here](https://github.com/IncQueryLabs/EMDW-MC/tree/master/com.incquerylabs.emdw.umlintegration.transformation.test/model/worker).<br/>
You can find more example models [here](https://github.com/IncQueryLabs/EMDW-MC/tree/master/com.incquerylabs.emdw.cpp.transformation.test/model)