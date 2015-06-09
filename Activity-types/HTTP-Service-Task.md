An HTTP service task is a [[service task]] that consists of an HTTP interface.

### Java API

[`com.effektif.workflow.api.activities.HttpServiceTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/HttpServiceTask.html)

```java
HttpServiceTask activity = new HttpServiceTask().id("publishReleaseNotes");
```

### JSON

```json
{
  "type" : "httpServiceTask",
  "id" : "publishReleaseNotes"
}
```

### BPMN XML

```xml
<serviceTask id="publishReleaseNotes" effektif:type="http"/>
```