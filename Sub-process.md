A sub-process invokes another workflow and ends when the other workflow instance completes.

Attribute | Type | Description
---------|------|-------------
sub-workflow | workflow ID value | The workflow that this activity invokes.
sub-workflow source | BPMN ID value | The sub-workflow’s external ID.

### Java API

[`com.effektif.workflow.api.activities.SubProcess`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/SubProcess.html)

```java
SubProcess activity = new SubProcess()
  .id("runTests")
  .subWorkflowName("Run tests")
  .subWorkflowId(new WorkflowId(workflowId()));
activity.setSubWorkflowSource("releaseTests");
```

### JSON

```json
{
  "id" : "runTests",
  "type" : "subProcess",
  "subWorkflowId" : "software-release",
  "subWorkflowSource" : "releaseTests"
}
```

### BPMN XML

```xml
<subProcess id="runTests" effektif:subWorkflowId="software-release" effektif:subWorkflowSource="releaseTests"/>
```