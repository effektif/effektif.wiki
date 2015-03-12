![Start Event](Activity-types/Start-Event.png)

A start event activates its outgoing flow.
A process may have zero or more start events.

### Java API

[`com.effektif.workflow.api.activities.StartEvent`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/StartEvent.html)

```java
StartEvent activity = new StartEvent("codeComplete");
```

### JSON

```json
{
  "type" : "startEvent",
  "id" : "codeComplete"
}
```

### BPMN XML

```xml
<startEvent id="codeComplete"/>
```