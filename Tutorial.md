This tutorial introduces the Effektif workflow engine from scratch, 
with example code and explanations along the way.
If you already know how to use a workflow engine and want to dive straight in, 
then start with the [[Maven dependency and API overview]] instead.

The code for this tutorial is based on the command-line Java application in `effektif-examples/cli/`.


## Setting up the project

Before you start writing code, create a new empty Maven project using your IDE or text editor.

Add the following Maven configuration file, to specify the Effektif dependency.

```xml
<!-- /pom.xml -->
```

## Define a workflow using the Java API

This tutorial starts with a simple workflow for a software release that consists of three tasks, performed one after the other.

![Workflow model](../master/files/README-diagram.png?raw=true)

In Effektif, you can define a workflow using either BPMN XML or using the Java API. Start with the Java API to keep things simple.

Add the following Java class to define the workflow.


