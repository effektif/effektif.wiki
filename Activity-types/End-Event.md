![End Event](Activity-types/End-Event.png)

An end event completes the incoming flow, 
and ends the whole workflow if there are no other active flows.
A process may have zero or more start events.

### Java API

[`com.effektif.workflow.api.activities.EndEvent`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/EndEvent.html)

```java
EndEvent activity = new EndEvent();
activity.setId("releaseComplete");
activity.setName("software released");
activity.setDescription("Ends the process when the release is complete.");
```

### JSON

```json
{
  "id" : "releaseComplete",
  "type" : "endEvent",
  "name" : "software released",
  "description" : "Ends the process when the release is complete."
}
```

### BPMN XML

```xml
<endEvent id="releaseComplete" name="software released">
  <documentation>Ends the process when the release is complete.</documentation>
</endEvent>
```