### Listeners

Java API: [`com.effektif.workflow.impl.WorkflowExecutionListener`](http://effektif.github.io/javadoc/com/effektif/workflow/impl/WorkflowExecutionListener.html)

**Warning: unstable, advanced feature.** Listeners are an advanced feature and not 
yet considered stable.  Therefore, they are not part of the API, but only 
available when casting the workflow engine to `WorkflowEngineImpl`.

You can register listeners in the workflow engine like this:

```java
Configuration configuration = new MongoMemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
WorkflowEngineImpl workflowEngineImpl = (WorkflowEngineImpl) workflowEngine;  
workflowEngineImpl.addWorkflowExecutionListener(yourListener)
```

Your listener will be invoked for every activity instance on every workflow.

Listeners are not persisted.  You have to ensure they are added 
to each workflow engine each time it is started/booted.   

For examples, please see `ExecutionListenerTest` and `LoopMonitoringTest` in 
`effektif-workflow-impl/src/test/java/com/effektif/workflow/test/implementation`.