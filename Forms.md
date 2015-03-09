Forms are specified in FormTriggers and UserTasks.  The fields reference data in the variables.
To specify a form on a form trigger or user task, it's sufficient to reference the variables.
When the forms are rendered, the engine will resolve the name and types from the variable.

In the following examples, it's assumed that v1 and v2 are variable ids in the workflow you're defining.

Specify a workflow in Java

```java
Form form = new Form()
  .description("Form description")
  .field("v1")
  .field(new FormField()
    .binding("v2")
    .readOnly()
    .required());
```

To specify a workflow in JSON

```json
{
  "description" : "Form description",
  "fields" : [ {
    "binding" : {
      "expression" : "v1"
    }
  }, {
    "binding" : {
      "expression" : "v2"
    }
  } ]
}
```