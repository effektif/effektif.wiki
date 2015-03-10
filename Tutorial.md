This tutorial introduces the Effektif workflow engine from scratch, 
with example code and explanations along the way.
If you already know how to use a workflow engine and want to dive straight in, 
then start with the [[Maven dependency and API cheatsheet]] instead.

The code for this tutorial is based on the command-line Java application in `effektif-examples/cli/`.


## Setting up the project

Before you start writing code, create a new empty Maven project using your IDE or text editor.

Add the following Maven configuration file, to specify the Effektif dependency.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.effektif.example</groupId>
  <artifactId>tutorial</artifactId>
  <version>0.1</version>
  <properties>
    <maven.compiler.source>1.7</maven.compiler.source>
    <maven.compiler.target>1.7</maven.compiler.target>
  </properties>
  <name>Tutorial</name>
  <dependencies>
    <dependency> 
      <groupId>com.effektif</groupId>
      <artifactId>effektif-workflow-impl</artifactId>
      <version>3.0.0-alpha1-SNAPSHOT</version>
    </dependency>
  </dependencies>
</project>
```

## Define a workflow using the Java API

This tutorial starts with a simple workflow for a software release that consists of three tasks, performed one after the other.

![Workflow model](../raw/master/files/README-diagram.png)

In Effektif, you can define a workflow using either BPMN XML or using the Java API. Start with the Java API to keep things simple.

Add a Java class to define the workflow:

```java
// src/main/java/SoftwareRelease.java
import com.effektif.workflow.api.activities.EmailTask;
import com.effektif.workflow.api.activities.UserTask;
import com.effektif.workflow.api.workflow.Workflow;

public class SoftwareRelease {
  public static Workflow workflow = new Workflow()
    .sourceWorkflowId("release")
    .activity("Move open issues", new UserTask()
      .transitionToNext())
    .activity("Check continuous integration", new UserTask()
      .transitionToNext())
    .activity("Notify community", new EmailTask()
      .to("releases@example.com")
      .subject("New version released")
      .bodyText("Enjoy!"));
}
```

> See: [[Building workflows]] which describes other ways to define workflows.

Compile the project to check that the dependencies are working:

    mvn compile

Now you are ready to deploy this workflow in a running workflow engine.


## Starting the workflow engine and deploying the workflow

After defining a workflow, the next step is to deploy it in the process engine. To do this, you have to create a workflow engine configuration, and use that to start a workflow engine. Add the following main class:

```java
// src/main/java/Application.java

import com.effektif.workflow.api.Configuration;
import com.effektif.workflow.api.WorkflowEngine;
import com.effektif.workflow.api.model.Deployment;
import com.effektif.workflow.impl.memory.MemoryConfiguration;

public class Application {

  private static Configuration configuration = new MemoryConfiguration();
  private static WorkflowEngine engine = configuration.getWorkflowEngine();
  
  public static void main(String... arguments) {
    Deployment deployment = engine.deployWorkflow(SoftwareRelease.workflow).checkNoErrorsAndNoWarnings();
    System.out.println("Deployed workflow " + deployment.getWorkflowId());
  }
}
```

The `Configuration` and `WorkflowEngine` declarations are static fields, because you only have to create them once and can re-use them for all interactions.

Now you can run the class to see the workflow engine deploy the workflow:

    mvn exec:java -Dexec.mainClass="Application"

The output will be something like this:

    15:23:45.069 [main] DEBUG c.e.workflow.api.WorkflowEngine - Deploying workflow
    Deployed workflow ebe87195-ba0b-492b-a744-24d020855543

> Note: alternatively, you could put this code in a unit test, or use an action-based MVC web application framework and put the code in an action method.

This code uses a `MemoryConfiguration` for the workflow engine, so when you deploy the workflow it is only stored in memory. This is useful for testing, and simple examples like this one.

> See: [[Workflow engine types]] for a description of alternative configurations.

Now you have a workflow engine and a deployed workflow. This isn’t very interesting yet, so you need a way to interact with the workflow.


## Querying the workflow engine

To interact with the workflow engine, add a simple command line interface to the application. Add the the following code to the main method to read lines from the input and execute commands:

```java
// src/main/java/Application.java:21
while (true) {
  System.out.print("> ");
  BufferedReader input = new BufferedReader(new InputStreamReader(System.in));
  try {
    String commandLine = input.readLine().trim();
    switch (commandLine.split("\\s+")[0]) {
      case "quit":
        System.exit(0);
      case "workflows":
        listWorkflows();
        break;
      default:
        System.out.println("unknown command\n");
    }
  } catch (IOException e) {
    throw new RuntimeException(e);
  }
}
```

Now add the new `listWorkflows` method that implements the `workflows` command:

```java
private static void listWorkflows() {
  for (Workflow workflow : engine.findWorkflows(new WorkflowQuery())) {
    System.out.println(workflow.getSourceWorkflowId());
  }
}
```

Try it out by running the application again, and entering the `workflows command`. The output should look like this:

    16:59:23.970 [main] DEBUG c.e.workflow.api.WorkflowEngine - Deploying workflow
    Deployed workflow 85597f16-7b00-4a23-a446-58e5e9897cc6
    > workflows
    release
    > quit

You’re making good progress now, but you still haven’t got a useful application. A workflow model is all very well, but a workflow’s purpose is to be executed, in order to achieve some result - releasing some software in this example.


## Executing the workflow

As you might expect, to start the workflow you will add a `start` command to the application. Add the new command to the `switch` statement:

```java
case "start":
  startWorkflow(commandLine);
  break;
```

## Using the `TaskService`

`tasks` command…

`task` command…

## Completing tasks

`complete` command…