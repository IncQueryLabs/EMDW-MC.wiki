Welcome to the EMDW-MC wiki!

Use the **Pages** panel to navigate to the available subpages.

If you are new here, start on [[this page|Getting-Started]] and read the [[user guide|User-Guide]].

## Overview

The EMDW Model Compiler processes UML models to generate executable source code.
The input and internal models are subject to validation, as described in [[Validation-Rules]].
The main steps of the compilation are:

1. Incremental mapping of UML to an internal xtUML model representation.
  * See details in [[UML-Integration]]
1. Preparing an initial OOPL model based on the xtUML model.
  * See details in [[xtUML-CPP-Transformation]]
1. Processing the action code in the UML model and updating the initial OOPL model.
1. Batch generation of source code from the OOPL model.
  * See details in [[CPP-Code-Generation]]
1. Serializing the source code to files and folders on disk.

## Testing related information

* [[RALF-Language-Unit-Tests]]
* [[Smoke-testing-EMDW-MC]]
* [[Transformation-test-case-specification]]

## Details

* The mapping from UML to xtUML to C++ model is visualized for some basic elements in [[Model-transformation-visualizations]].
* Information on header includes is found [[here|Includes]].