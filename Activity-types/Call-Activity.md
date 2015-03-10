A call activity invokes another workflow and ends when the other workflow instance completes.

Attribute | Type | Description
---------|------|-------------
sub-workflow | workflow ID | The workflow that this activity invokes.
sub-workflow source | BPMN ID | The sub-workflow’s external ID.

### Java API

[`com.effektif.workflow.api.activities.Call`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/Call.html)

### JSON

```json
{
  "type" : "call",
  "id" : "runTests",
  "subWorkflowId" : "releaseTests1",
  "subWorkflowSource" : "releaseTests"
}
```

### BPMN XML

```xml
<callActivity id="investigateRequest"/>
```