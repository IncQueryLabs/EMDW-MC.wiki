# Summary

![High level overview](./images/architecture/high-level-overview.png)

The EMDW Model Compiler (*MC*) is an Eclipse based tool for generating source code for applications developed by UML modeling techniques.
*MC* is developed on top of a technology stack that includes an extensible, state-of-the-art integrated development environment (Eclipse) and
model-driven software development frameworks (including EMF, Xtext, EMF-IncQuery, VIATRA). The main functionality of *MC* is provided by
a set of independent components that are executed in a workflow to deliver source code from the UML models. These components include
(1) a live synchronization between xUML-RT UML models and the xUML-RT EMF model representation, (2) a model-to-model transformation from the intermediate model to 
a high-level source code model (e.g. C++ classes, includes and files) and (3) a model-to-text transformation to produce the source code from the 
source code model.

# Contents

1. [[Applied Technologies|Architecture#applied-technologies]]
1. [[Metamodels|Architecture#metamodels]]
1. [[High-level components|Architecture#high-level-components]]

# Applied Technologies

## Eclipse Platform 

[**Website**](https://eclipse.org/)

Eclipse is a platform that has been designed from the ground up for building integrated web and application development tooling.
By design, the platform does not provide a great deal of end user functionality by itself.
The value of the platform is what it encourages: rapid development of integrated features based on a plug-in model.

Eclipse provides a common user interface (UI) model for working with tools.
It is designed to run on multiple operating systems while providing robust integration with each underlying OS.
Plug-ins can program to the Eclipse portable APIs and run unchanged on any of the supported operating systems. 

At the core of Eclipse is an architecture for dynamic discovery, loading, and running of plug-ins.
The platform handles the logistics of finding and running the right code. The platform UI provides a standard user navigation model.
Each plug-in can then focus on doing a small number of tasks well.

## Eclipse Modeling Framework (EMF)

[**Website**](https://eclipse.org/modeling/emf/)

Eclipse Modeling Framework is a Java framework and code generation facility for building tools and other applications based on a structured model.
EMF provides a meta-model (Ecore) for describing structured models.
Using these structured models EMF provides tools and runtime support to produce a set of Java
classes representing the model in Java Virtual Machine (JVM),
a set of adapter classes that enable viewing and a basic editor.

## Papyrus

[**Website**](https://www.eclipse.org/papyrus/)

Papyrus is aiming at providing an integrated and user-consumable environment for editing any kind of EMF model and
particularly supporting UML and related modeling languages such as SysML and MARTE.
Papyrus provides diagram editors for EMF-based modeling languages amongst them UML 2 and SysML and
the glue required for integrating these editors (GMF-based or not) with other tools.
Papyrus also offers a very advanced support of UML profiles that enables users to define editors for DSLs based on the UML 2 standard.


## Xtext

[**Website**](https://eclipse.org/Xtext/)

Xtext is a framework for development of programming languages and domain specific languages.
It covers all aspects of a complete language infrastructure, from parsers, over linker,
compiler or interpreter to fully-blown top-notch Eclipse IDE integration.
It comes with built-in defaults for all these aspects which at the same time can be easily tailored to the individual needs of DSLs.

## Xtend

[**Website**](https://eclipse.org/xtend/)

Xtend is a flexible and expressive dialect of Java, which compiles into readable Java 5 compatible source code.
Any existing Java library can be used seamlessly.
The compiled output is readable and pretty-printed, and tends to run as fast as the equivalent handwritten Java code.

## EMF-IncQuery

[**Website**](https://www.eclipse.org/incquery/)

EMF-IncQuery is a framework for defining declarative graph queries over EMF models,
and executing them efficiently without manual coding in an imperative programming language such as Java.

The query language of EMF-IncQuery is highly expressive and supports query libraries, transitive closure, negative application conditions and check expressions. The language is defined in Xtext and has a textual editor with advanced editing features like syntax highlighting, content assist, validation and quick fixes.

## VIATRA

[**Website**](https://www.eclipse.org/viatra/)

The VIATRA framework supports the development of model transformations with specific focus on event-driven, reactive transformations.
Building upon the incremental query support of the EMF-IncQuery project, VIATRA offers (1) a language to define and (2) a reactive engine to execute transformations upon changes in the underlying model.

## XSemantics

[**Website**](http://xsemantics.sourceforge.net/)

XSemantics is a DSL (implemented in Xtext itself) for writing type systems, reduction rules,
interpreters (and in general relation rules) for languages implemented in Xtext.
It then generates Java code that can be used in your language implemented in Xtext
for scoping and validation (it can also generate a validator in Java).

# Metamodels

## Overview

![Metamodels](./images/architecture/metamodels.png)

## UML

[Website](https://www.eclipse.org/modeling/mdt/?project=uml2)

## rALF

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.incquerylabs.uml.ralf)

## XTUMLRT

### Common

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/org.eclipse.papyrusrt.xtumlrt.common.model)

Commonly used by [Papyrus-RT](https://projects.eclipse.org/projects/modeling.papyrus-rt) and *MC*

### XTUML

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/org.eclipse.papyrusrt.xtumlrt.xtuml.model)

### UML-XTUMLRT Traceability

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.incquerylabs.emdw.umlintegration.trace)

## OOPL and language specific metamodels

### OOPL

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.ericsson.xtumlrt.oopl.model)

### CPP

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.ericsson.xtumlrt.oopl.cpp.model)

### Java

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.ericsson.xtumlrt.oopl.java.model)

Not created yet

## Platform

No source yet

## Transformation configuration

No source yet

# High-level components

## Overview

The complete workflow of *MC* is built from several components, some of these components are working in an incremental mode while others are executed in batch processing phases. The incremental components, such as the xUML-RT bridge are activated when the UML model is opened and react to events when they happen. The other components are called explicitly when the user starts the code generation process.

![Architecture overview](./images/architecture/overview.png)

* The xUML-RT bridge is an incremental component that performs the live synchronization between an opened xUML-RT UML model and the corresponding xUML-RT EMF model. 
* The 

## xUML-RT bridge

## xUML-RT to OOPL model-to-model transformation

![structure details](./images/architecture/structure_detail.png)

## OOPL to source code model-to-text transformation

## rALF editor

## rALF snippet compiler