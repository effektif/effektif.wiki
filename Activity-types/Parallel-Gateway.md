![Parallel Gateway](Activity-types/Parallel-Gateway.png)

A parallel gateway is used to fork and join sequence flows for executing tasks in parallel.

Attribute | Type | Description
----------|------|-------------


### Java API

`com.effektif.workflow.api.activities.ParallelGateway`

### JSON

```json
{
}
```

### BPMN XML

```xml
<parallelGateway id="fork" gatewayDirection="Diverging"/>

<parallelGateway id="fork" gatewayDirection="Converging"/>
```