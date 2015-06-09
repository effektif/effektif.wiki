A call activity invokes another workflow and ends when the other workflow instance completes.

Attribute | Type | Description
---------|------|-------------
sub-workflow | workflow ID value | The workflow that this activity invokes.
sub-workflow source | BPMN ID value | The sub-workflow’s external ID.

### Java API

[`com.effektif.workflow.api.activities.Call`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/Call.html)

```java
Call activity = new Call()
  .id("runTests")
  .subWorkflowName("Run tests")
  .subWorkflowId(new WorkflowId(workflowId()));
activity.setSubWorkflowSource("releaseTests");
```

### JSON

```json
{
  "id" : "runTests",
  "type" : "call",
  "subWorkflowId" : "software-release",
  "subWorkflowSource" : "releaseTests"
}
```

### BPMN XML

```xml
<callActivity id="runTests" effektif:subWorkflowId="software-release" effektif:subWorkflowSource="releaseTests"/>
```