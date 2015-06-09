A receive task waits until a message is received.

### Java API

[`com.effektif.workflow.api.activities.ReceiveTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/ReceiveTask.html)

```java
ReceiveTask activity = new ReceiveTask().id("buildComplete");
```

### JSON

```json
{
  "type" : "receiveTask",
  "id" : "buildComplete"
}
```

### BPMN XML

```xml
<receiveTask id="buildComplete"/>
```