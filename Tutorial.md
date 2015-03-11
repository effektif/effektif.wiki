This tutorial introduces the Effektif workflow engine from scratch, 
with example code and explanations along the way.
If you already know how to use a workflow engine and want to dive straight in, 
then start with the [[Maven dependency and API cheatsheet]] instead.

The code for this tutorial is based on the command-line Java application in `effektif-examples/cli/`.


## Setting up the project

Before you start writing code, 
create a new empty Maven project using your IDE or text editor.

Add the following Maven configuration file, 
to specify the Effektif dependency.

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

This tutorial starts with a simple workflow for a software release that consists of three tasks, 
performed one after the other.

![Workflow model](../raw/master/files/README-diagram.png)

In Effektif, you can define a workflow using either BPMN XML or using the Java API. 
Start with the Java API to keep things simple.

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

After defining a workflow, 
the next step is to deploy it in the process engine.
To do this, you have to create a workflow engine configuration, 
and use that to start a workflow engine. 
Add the following main class:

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

The `Configuration` and `WorkflowEngine` declarations are static fields, 
because you only have to create them once and can re-use them for all interactions.

Now you can run the class to see the workflow engine deploy the workflow:

    mvn exec:java -Dexec.mainClass="Application"

The output will be something like this:

    15:23:45.069 [main] DEBUG c.e.workflow.api.WorkflowEngine - Deploying workflow
    Deployed workflow ebe87195-ba0b-492b-a744-24d020855543

> Note: alternatively, you could put this code in a unit test, 
or use an action-based MVC web application framework and put the code in an action method.

This code uses a `MemoryConfiguration` for the workflow engine, 
so when you deploy the workflow it is only stored in memory. 
This is useful for testing, and simple examples like this one.

> See: [[Workflow engine types]] for a description of alternative configurations.

Now you have a workflow engine and a deployed workflow. 
This isn’t very interesting yet, 
so you need a way to interact with the workflow.


## Querying the workflow engine

To interact with the workflow engine, 
add a simple command line interface to the application. 
Add the the following code to the main method to read lines from the input and execute commands:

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

Try it out by running the application again, 
and entering the `workflows command`. 
The output should look like this:

    16:59:23.970 [main] DEBUG c.e.workflow.api.WorkflowEngine - Deploying workflow
    Deployed workflow 85597f16-7b00-4a23-a446-58e5e9897cc6
    > workflows
    release
    > quit

You’re making good progress now, 
but you still haven’t got a useful application. 
A workflow model is all very well, 
but a workflow’s purpose is to be executed, 
in order to achieve some result - 
releasing some software in this example.


## Executing the workflow

As you might expect, 
to start the workflow you will add a `start` command to the application. 
Add the new command to the `switch` statement:

```java
case "start":
  startWorkflow(commandLine);
  break;
```

Add add the implementation method:

```java
private static void startWorkflow(String commandLine) {
  String workflowId = commandLine.substring("start".length()).trim();
  for (Workflow workflow : engine.findWorkflows(new WorkflowQuery().workflowSource(workflowId))) {
    final TriggerInstance trigger = new TriggerInstance().workflowId(workflow.getId());
    engine.start(trigger);
    System.out.println("Started workflow " + workflow.getName());
  }
}
```

In this code, the workflow engine allows you to use a `WorkflowQuery` to find the requested workflow and start it. The next step is to interact with the running workflow, 
via the tasks that the engine creates for the activities in the workflow model.


## Using the `TaskService` to access tasks

When you start the workflow, 
the workflow engine creates a task for the _Move open issues_ user task that is the first activity in the sequence. To see these tasks, add a `tasks` command that lists open tasks, 
and a `task` command that shows the details of a single task.

As before, add the new commands to the `switch` statement:

```java
case "task":
  showTask(commandLine);
  break;
case "tasks":
  listOpenTasks();
  break;
```

The `listOpenTasks` method will use a query to fetch a list of tasks that are open. 
Before you can do this, 
declare the `TaskService` with the `configuration` and `engine` static fields at the top of the class:

```java
private static TaskService taskService = configuration.getTaskService();
```

Now, add the `listOpenTasks` method, 
which uses the `TaskService` to execute the query:

```java
private static void listOpenTasks() {
  for (Task task : taskService.findTasks(new TaskQuery().open())) {
    System.out.println(String.format("  %s: %s (%s)",
      task.getId(), task.getName(), task.getSourceWorkflowId()));
  }
}
```

Similarly, add the `showTask` method will use a `JsonService` to output task properties in JSON format. 
Add the service declaration at the top of the file:

```java
private static JsonService jsonService = configuration.get(JsonService.class);
```

Then add the `showTask` method itself:

```java
private static void showTask(String commandLine) {
  String taskId = commandLine.substring("task".length()).trim();
  Task task = taskService.findTaskById(taskId);
  System.out.println(jsonService.objectToJsonStringPretty(task));
}
```

Run the application to see the output:

	Deployed workflow 3202c3fd-c13e-49df-b5b3-12fe1efee0ab
	> start release
	Started workflow Software release
	> tasks
	  1: Move open issues (release)
	> task 1
	{
	  "id" : "1",
	  "name" : "Move open issues",
	  "lastUpdated" : "2015-03-10T16:30:55.666",
	  "activityId" : "Move open issues",
	  "activityInstanceId" : "1",
	  "workflowInstanceId" : "0907cd45-92aa-405c-8925-1e6745e59666",
	  "sourceWorkflowId" : "release",
	  "workflowId" : "3202c3fd-c13e-49df-b5b3-12fe1efee0ab"
	}

The `tasks` command lists a single task, 
with ID `1` and workflow ID `release`. 
The `task` command uses this task ID to select the task.

The _Move open issues_ task is the first of three activities in the workflow you defined. 
To see the next tasks, you need to be able mark the first task as _complete_. 
To complete this section of the tutorial, then, 
add one last command to your application.

## Completing tasks

The final step in this section is to add a `complete` command 
that takes a task ID argument and marks the task as complete. 
As before, add the command to the `switch` statement:

```java
case "complete":
  completeTask(commandLine);
  break;
```

Then add the `completeTask` method:

```java
private static void completeTask(String commandLine) {
  String taskId = commandLine.substring("complete".length()).trim();
  Task task = taskService.completeTask(taskId);
  System.out.println(String.format("Completed task %s: %s (%s)",
    task.getId(), task.getName(), task.getSourceWorkflowId()));
}
```

## Tutorial source code

Here is the complete code for the `Application.java` file, 
in addition to the `pom.xml` and `SoftwareRelease.java` files shown above:

```java
import com.effektif.workflow.api.Configuration;
import com.effektif.workflow.api.WorkflowEngine;
import com.effektif.workflow.api.model.Deployment;
import com.effektif.workflow.api.model.TriggerInstance;
import com.effektif.workflow.api.query.WorkflowQuery;
import com.effektif.workflow.api.task.Task;
import com.effektif.workflow.api.task.TaskQuery;
import com.effektif.workflow.api.task.TaskService;
import com.effektif.workflow.api.workflow.Workflow;
import com.effektif.workflow.impl.json.JsonService;
import com.effektif.workflow.impl.memory.MemoryConfiguration;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class Application {

  private static Configuration configuration = new MemoryConfiguration();
  private static WorkflowEngine engine = configuration.getWorkflowEngine();
  private static TaskService taskService = configuration.getTaskService();
  private static JsonService jsonService = configuration.get(JsonService.class);

  public static void main(String... arguments) {
    Deployment deployment = engine.deployWorkflow(SoftwareRelease.workflow).checkNoErrorsAndNoWarnings();
    System.out.println("Deployed workflow " + deployment.getWorkflowId());

    while (true) {
      System.out.print("> ");
      BufferedReader input = new BufferedReader(new InputStreamReader(System.in));
      try {
        String commandLine = input.readLine().trim();
        switch (commandLine.split("\\s+")[0]) {
          case "complete":
            completeTask(commandLine);
            break;
          case "quit":
            System.exit(0);
          case "start":
            startWorkflow(commandLine);
            break;
          case "task":
            showTask(commandLine);
            break;
          case "tasks":
            listOpenTasks();
            break;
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
  }

  private static void completeTask(String commandLine) {
    String taskId = commandLine.substring("complete".length()).trim();
    Task task = taskService.completeTask(taskId);
    System.out.println(String.format("Completed task %s: %s (%s)",
      task.getId(), task.getName(), task.getSourceWorkflowId()));
  }

  private static void listOpenTasks() {
    for (Task task : taskService.findTasks(new TaskQuery().open())) {
      System.out.println(String.format("%s: %s (%s)",
        task.getId(), task.getName(), task.getSourceWorkflowId()));
    }
  }

  private static void listWorkflows() {
    for (Workflow workflow : engine.findWorkflows(new WorkflowQuery())) {
      System.out.println(workflow.getSourceWorkflowId());
    }
  }

  private static void showTask(String commandLine) {
    String taskId = commandLine.substring("task".length()).trim();
    Task task = taskService.findTaskById(taskId);
    System.out.println(jsonService.objectToJsonStringPretty(task));
  }

  private static void startWorkflow(String commandLine) {
    String sourceWorkflowId = commandLine.substring("start".length()).trim();
    List<Workflow> workflows = engine.findWorkflows(new WorkflowQuery().workflowSource(sourceWorkflowId));
    for (Workflow workflow : workflows) {
      final TriggerInstance trigger = new TriggerInstance().workflowId(workflow.getId());
      engine.start(trigger);
      System.out.println("Started workflow " + workflow.getName());
    }
  }
}
```

Now you have a simple workflow application in less than 100 lines of code, 
plus the workflow definition and Maven configuration.