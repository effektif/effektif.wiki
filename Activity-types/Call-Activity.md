A call activity invokes another workflow and ends when the other workflow instance completes.

Attribute | Type | Description
---------|------|-------------
sub-workflow | workflow ID value | The workflow that this activity invokes.
sub-workflow source | BPMN ID value | The sub-workflow’s external ID.

### Java API

[`com.effektif.workflow.api.activities.Call`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/Call.html)

```java
Call activity = new Call("runTests")
  .subWorkflowName("Run tests")
  .subWorkflowId("releaseTests1");
```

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
<callActivity id="runTests"/>
```