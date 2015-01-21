# Effektif

```java
// Create the default (in-memory) workflow engine
WorkflowEngine workflowEngine = new MemoryWorkflowEngineConfiguration()
  .initialize()
  .getWorkflowEngine();

// Create a workflow
Workflow workflow = new Workflow()
  .activity(new NoneTask("a")
    .transitionTo("b"))
  .activity(new NoneTask("b"));

// Deploy the workflow to the engine
workflow = workflowEngine.deployWorkflow(workflow);

// Start a new workflow instance
WorkflowInstance workflowInstance = workflowEngine
  .startWorkflowInstance(workflow);

assertTrue(workflowInstance.isEnded());

```
