![Start Event](Activity-types/Start-Event.png)

A start event activates its outgoing flow.
A process may have zero or more start events.

### Java API

[`com.effektif.workflow.api.activities.StartEvent`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/StartEvent.html)

```java
StartEvent activity = new StartEvent();
activity.setId("codeComplete");
activity.setName("code complete");
activity.setDescription("Starts the process when the code is ready to release.");
```

### JSON

```json
{
  "type" : "startEvent",
  "id" : "codeComplete",
  "name" : "code complete",
  "description" : "Starts the process when the code is ready to release."
}
```

### BPMN XML

```xml
<startEvent id="codeComplete" name="code complete">
  <documentation>Starts the process when the code is ready to release.</documentation>
</startEvent>
```