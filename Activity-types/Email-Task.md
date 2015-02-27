![Email Task](Activity-types/Email-Task.png)

An email task is a kind of [[service task]] that sends an e-mail.
This is modelled as a [[service task]] rather than as a BPMN ‘send’ event to make Effektif’s process model easier to understand.
A service task is an appropriate mapping because you can think of sending an email as calling an external ‘email connector’ - a black box service external to the process engine.

Attribute | Type | Description
----------|------|-------------


### Java API

`com.effektif.workflow.api.activities.EmailTask`

### JSON

```json
{
}
```

### BPMN XML

```xml
<serviceTask id="sendMail" effektif:type="email">
```