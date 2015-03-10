This tutorial introduces the Effektif workflow engine from scratch, 
with example code and explanations along the way.
If you already know how to use a workflow engine and want to dive straight in, 
then start with the [[Maven dependency and API overview]] instead.

The code for this tutorial is based on the command-line Java application in `effektif-examples/cli/`.


## Setting up the project

Before you start writing code, create a new empty Maven project using your IDE or text editor.

Add the following Maven configuration file, to specify the Effektif dependency.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- /pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.effektif.example</groupId>
  <artifactId>tutorial</artifactId>
  <version>0.1</version>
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

Add the following Java class to define the workflow.

```java
// /src/main/java/SoftwareRelease.java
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

Compile the project to check that the dependencies are working:

    mvn compile

Now you are ready to deploy this workflow in a running workflow engine.


## Starting the workflow engine and deploying the workflow

main class…

> Note: alternatively, you could put this code in a unit test, or use an action-based MVC web application framework and put the code in an action method.

memory configuration

> Note: other configuration options…


## Querying the workflow engine

command line interface to list workflows…

`workflows ` command…


## Executing the workflow

`start` command…


## Using the `TaskService`

`tasks` command…

`task` command…

## Completing tasks

`complete` command…
