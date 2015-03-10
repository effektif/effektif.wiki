When publishing a workflow for the first time, set the `sourceWorkflowId`
if you want to enable versioning on it.
 
```java
Workflow workflow = new Workflow()
  .sourceWorkflowId("Release")
  ...;
  
workflowEngine.deploy(workflow);
```

The sourceWorkflowId references the 
source format of the workflow.  The source format will change over time.
Each time you want to create a new version you deploy it into the engine. 

Deploying a new version:

```java
Workflow workflow = new Workflow()
  .sourceWorkflowId("Release")
  ...;
  
workflowEngine.deploy(workflow);
```

Starting a workflow instance in the latest version of a workflow

```java
workflowEngine.start(new TriggerInstance()
  .sourceWorkflowId("Release");
```
