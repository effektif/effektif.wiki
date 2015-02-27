![End Event](Activity-types/End-Event.png)

An end event completes the incoming flow, 
and ends the whole workflow if there are no other active flows.
A process may have zero or more start events.

### Java API

`com.effektif.workflow.api.activities.EndEvent`

### JSON

```json
{
  "type" : "endEvent",
  "id" : "releaseComplete"
}
```

### BPMN XML

```xml
<endEvent id="theEnd"/>
```