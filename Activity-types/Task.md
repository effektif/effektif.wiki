![Task](Activity-types/Task.png)

This task doesn't do anything, it just continues (aka no-op, or pass-through).
This is used while developing process models as a placeholder for another activity type.

### Java API

[`com.effektif.workflow.api.activities.NoneTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/NoneTask.html)

```java
NoneTask activity = new NoneTask().id("verifyRequirements");
```

### JSON

```json
{
  "type" : "noneTask",
  "id" : "verifyRequirements"
}
```

### BPMN XML

```xml
<task id="verifyRequirements"/>
```