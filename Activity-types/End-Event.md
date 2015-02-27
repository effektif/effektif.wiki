![End Event](Activity-types/End-Event.png)

An end event completes the incoming flow, 
and ends the whole workflow if there are no other active flows.
A process may have zero or more start events.

Attribute | Type | Description
----------|------|-------------


### Java API

`com.effektif.workflow.api.activities.EndEvent`

### JSON

```json
{
}
```

### BPMN XML

```xml
<endEvent id="theEnd"/>
```