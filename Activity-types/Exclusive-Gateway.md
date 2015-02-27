![Exclusive Gateway](Activity-types/Exclusive-Gateway.png)

An exclusive gateway is used to fork and join sequence flows for conditionally executing tasks.

### Java API

`com.effektif.workflow.api.activities.ExclusiveGateway`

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
<exclusiveGateway id="fork" gatewayDirection="Diverging"/>

<exclusiveGateway id="fork" gatewayDirection="Converging"/>
```