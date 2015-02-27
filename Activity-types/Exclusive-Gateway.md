![Exclusive Gateway](Activity-types/Exclusive-Gateway.png)

An exclusive gateway is used to fork and join sequence flows for conditionally executing tasks.

Attribute | Type | Description
----------|------|-------------


### Java API

`com.effektif.workflow.api.activities.ExclusiveGateway`

### JSON

```json
{
}
```

### BPMN XML

```xml
<exclusiveGateway id="fork" gatewayDirection="Diverging"/>

<exclusiveGateway id="fork" gatewayDirection="Converging"/>
```