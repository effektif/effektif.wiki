![Script Task](Activity-types/Script-Task.png)

A script task contains JavaScript code that will be executed by the process engine.

Attribute | Type | Description
----------|------|-------------
script | text value | Script source code.

### Java API

[`com.effektif.workflow.api.activities.ScriptTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/ScriptTask.html)

```java
ScriptTask activity = new ScriptTask()
  .id("postToTeamChat")
  .script(new Script().language("javascript")
  .script("console.log('TODO');")
  .mapping("Version", "version"));
activity.name("Announce release in chat room")
  .description("Announce the release in the developer chat room.");
```

### JSON

```json
{
  "type" : "scriptTask",
  "script" : {
    "language" : "javascript",
    "script" : "console.log('TODO');",
    "mappings" : {
      "Version" : "version"
    }
  },
  "id" : "postToTeamChat",
  "name" : "Announce release in chat room",
  "description" : "Announce the release in the developer chat room."
}
```

### BPMN XML

```xml
<scriptTask id="postToTeamChat" name="Announce release in chat room">
  <documentation>Announce the release in the developer chat room.</documentation>
  <extensionElements>
	<effektif:language>javascript</e:language>
	<effektif:script>console.log('TODO');</e:script>
	<effektif:mapping scriptVariableName="Version" workflowVariableId="version"/>
  </extensionElements>
</scriptTask>
```