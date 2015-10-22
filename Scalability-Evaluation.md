# Scalability Evaluation

## Overview

![Scalability evaluation overview](./Scalability_Evaluation/Scalability_Evaluation/Dia8.PNG)

## How to use Scalability Evaluation Test

### As JUnit Plugin test

You can run the com.incquerylabs.emdw.cpp.performance.test as JUnit Plugin test.

You only need to create properties file and models in this project root (or anywhere else) and setup the attributes values correctly in the tests. You can use sample properties file (with corrected uml model path) which is in the samples folder.

### As RCP App run from Eclipse

You can run the product from the Eclipse but you need to add these following arguments: `<config.file.path> <run.index> <target.folder.path> <relative.root.path>`

Help for arguments:
 - `<config.file.path>`: the properties file path which contains the necessary parameters for the run
 - `<run.index>`: this argument can differentiate the runnings
 - `<target.folder.path>`: the folder's path where the log and result json will be generated
 - `<relative.root.path>`: if you use relative path in the config file for the uml model, which root is different than the actual folder (__optional__)

### As exported RCP App

First of all you need to export the RCP App. For this open the performance_test.product file and use the _Eclipse Product export wizard_ under the Exporting at the Overview page.

After the exporting you can run the RCP App.

If you use Windows you can start the app from the command window with the following command (you need the eclipse.exe full path if you are not in its folder):
```
eclipse.exe <config.file.path> <run.index> <target.folder.path> <relative.root.path>
```

The meaning of arguments is the same as in the previous chapter. If you want to see the console output of the running program you need an extra argument (`-console`) at the end of the command.

## Input property file def

You can configure the performance test through a properties file.

Details: [Input properties file](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation---Input-property-file)

## Benchmark

Details: [Benchmark description](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation---Benchmark-description)

## Init

Details: [Initialization](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation---Initialization)

## Model modification

Details: [Model modification](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation---Model modification)

## Process

![Scalability evaluation process](./Scalability_Evaluation/Scalability_Evaluation.gif)