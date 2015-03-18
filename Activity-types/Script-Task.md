![Script Task](Activity-types/Script-Task.png)

A script task contains JavaScript code that will be executed by the process engine.

Attribute | Type | Description
----------|------|-------------
script | text value | Script source code.

### Java API

[`com.effektif.workflow.api.activities.ScriptTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/ScriptTask.html)

```java
ScriptTask activity = new ScriptTask("postToTeamChat")
  .script(new Script()
    .language("javascript")
    .script("console.log('TODO');")
    .mapping("Version", "version"));
```

### JSON

```json
{
  "type" : "scriptTask",
  "id" : "postToTeamChat",
  "script" : {
    "language" : "javascript",
    "script" : "console.log('TODO');",
    "mappings" : {
      "Version" : "version"
    }
  }
}
```

### BPMN XML

```xml
<scriptTask id="postToTeamChat">
  <extensionElements>
	<effektif:language value="javascript"/>
	<effektif:mapping scriptVariable="Version" workflowVariable="version"/>
	<effektif:script><![CDATA[console.log('TODO');]]></effektif:script>
  </extensionElements>
</scriptTask>
```