The simplest way to deploy a workflow is like this

```java
ExecutableWorkflow workflow = ...;
  
workflowEngine.deploy(workflow);
```

The workflow may be defined in java with the fluent api, it can be the result of 
the BPMN parser or it can be parsed from JSON.

If you want to version your workflows, use `sourceWorkflowId` like this:
 
```java
ExecutableWorkflow workflow = new ExecutableWorkflow()
  .sourceWorkflowId("Release")
  ...;
  
workflowEngine.deploy(workflow);
```

The sourceWorkflowId references the 
source format of the workflow.  The source format will change over time.
Each time you want to create a new version you deploy it into the engine. 

For BPMN files, the sourceWorkflowId is automatically set to the 
id of the workflow. 

Deploying a new version:

```java
ExecutableWorkflow workflow = new ExecutableWorkflow()
  .sourceWorkflowId("Release")
  ...;
  
workflowEngine.deploy(workflow);
```

Starting a workflow instance in the latest version of a workflow

```java
workflowEngine.start(new TriggerInstance()
  .sourceWorkflowId("Release");
```
