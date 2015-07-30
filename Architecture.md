# Summary

The EMDW Model Compiler (*MC*) is an Eclipse based tool for generating source code for applications developed by UML modeling techniques.
*MC* is developed on top of a technology stack that includes an extensible, state-of-the-art integrated development environment (Eclipse) and
model-driven software development frameworks (including EMF, Xtext, EMF-IncQuery, VIATRA). The main functionality of *MC* is provided by
a set of independent components that are executed in a workflow to deliver source code from the UML models. These components include
(1) a live synchronization between UML models and an intermediate xUML-RT model representation, (2) a model-to-model transformation from the intermediate model to 
a high-level source code model (e.g. C++ classes, includes and files) and (3) a model-to-text transformation to produce the source code from the 
source code model.

# Contents

1. [[Applied Technologies|Architecture#applied-technologies]]
1. [[Metamodels|Architecture#metamodels]]
1. [[High-level components|Architecture#high-level-components]]

# Applied Technologies

## Eclipse Platform

[Website](https://eclipse.org/)

## Eclipse Modeling Framework (EMF)

[Website](https://eclipse.org/modeling/emf/)

## Papyrus

[Website](https://www.eclipse.org/papyrus/)

## Xtext

[Website](https://eclipse.org/Xtext/)

## Xtend

[Website](https://eclipse.org/xtend/)

## EMF-IncQuery

[Website](https://www.eclipse.org/incquery/)

## VIATRA

[Website](https://www.eclipse.org/viatra/)

## XSemantics

[Website](http://xsemantics.sourceforge.net/)

# Metamodels

## Overview

## UML

[Website](https://www.eclipse.org/modeling/mdt/?project=uml2)

## rALF

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/com.incquerylabs.uml.ralf)

## XTUMLRT

### Common

[Source](https://github.com/IncQueryLabs/EMDW-MC/tree/master/plugins/org.eclipse.papyrusrt.xtumlrt.common.model)

Commonly used by [Papyrus-RT](https://projects.eclipse.org/projects/modeling.papyrus-rt) and *MC*

### XTUML

### UML-XTUMLRT Traceability

## OOPL and language specific metamodels

### OOPL

### CPP

### Java

## Platform

## Transformation configuration

# High-level components

## Overview

## UML - xUML-RT bridge

## xUML-RT to OOPL model-to-model transformation

## OOPL to source code model-to-text transformation

## rALF editor

## rALF snippet compiler