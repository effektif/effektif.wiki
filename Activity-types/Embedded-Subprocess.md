An embedded subprocess invokes a workflow that is embedded in another workflow.

### Java API

[`com.effektif.workflow.api.activities.EmbeddedSubprocess`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/EmbeddedSubprocess.html)

```java
EmbeddedSubprocess activity = new EmbeddedSubprocess().id("tagRelease");
```

### JSON

```json
{
  "type" : "embeddedSubprocess",
  "id" : "tagRelease"
}
```

### BPMN XML

```xml
<subProcess id="tagRelease"/>
```