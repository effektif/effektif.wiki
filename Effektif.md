```java
// Create the in-memory workflow engine, easy for testing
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

# Contents

### [Getting started](Getting-started)