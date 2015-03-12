![Exclusive Gateway](Activity-types/Exclusive-Gateway.png)

An exclusive gateway is used to fork and join sequence flows for conditionally executing tasks.

### Java API

[`com.effektif.workflow.api.activities.ExclusiveGateway`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/ExclusiveGateway.html)

```java
ExclusiveGateway activity = (ExclusiveGateway) new ExclusiveGateway("fork")
  .defaultTransitionId("proceed");
```

### JSON

```json
{
  "type" : "exclusiveGateway",
  "id" : "fork",
  "defaultTransitionId" : "proceed"
}
```

### BPMN XML

```xml
<exclusiveGateway id="fork"/>
```