# Installation

* see [Getting started](Getting-Started)
* TODO how to check for installation problems and ensure everything is set up correctly
* TODO: Install guide here should be minimal (download eclipse, get one or maximu two update sites next, next and it should be ok)

# Opening models with Papyrus

* TODO perspective
* TODO "model set" files with same name hidden in a tree

# Invoking the code generation

The model compiler is invokable using the Papyrus editor's context menu's `Generate CPP code for selected UML model` entry.

![Context menu](./images/codegenContextMenu.png)

This transforms the xtUML model to the CPPModel and generates the C++ code.

* TODO what files are created

## Troubleshooting

* TODO invalid UML model
* TODO invalid XTUML model
* TODO unsupported configurations causing the CPP code generation to fail

## Known issues

* TODO exceptions on save (not contained in resource)
* TODO exception on CPP transformation (EIQ Rete add/remove during resource unload)

# Checking the generated code

* TODO what files are generated and to where