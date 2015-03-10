A Java service task is a [[service task]] that invokes a Java method.

### Java API

[`com.effektif.workflow.api.activities.JavaServiceTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/JavaServiceTask.html)

### JSON

```json
{
  "type" : "javaServiceTask",
  "id" : "profilePerformance"
}
```

### BPMN XML

```xml
<serviceTask id="publishReleaseNotes" effektif:type="java">
```