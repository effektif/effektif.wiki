![Parallel Gateway](Activity-types/Parallel-Gateway.png)

A parallel gateway is used to fork and join sequence flows for executing tasks in parallel.

When multiple transitions arrive in a parallel gateway, the gateway will only 
complete once as many executions arrived in the parallel gateway as there are 
incoming transitions.

The exception to this rule is when there is no more work to be done. For example,
if a second execution arrives in the parallel gateway and there is no other execution
in the scope, then the gateway also completes.

This exception also implies that a gateway can complete when an execution path 
ends somewhere else in the scope.  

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