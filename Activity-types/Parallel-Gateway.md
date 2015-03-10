![Parallel Gateway](Activity-types/Parallel-Gateway.png)

A parallel gateway is used to fork and join sequence flows for executing tasks in parallel.

### Java API

[`com.effektif.workflow.api.activities.ParallelGateway`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/ParallelGateway.html)

### JSON

```json
{
  "type" : "parallelGateway",
  "id" : "fork"
}
```

### BPMN XML

```xml
<parallelGateway id="fork" gatewayDirection="Diverging"/>

<parallelGateway id="fork" gatewayDirection="Converging"/>
```