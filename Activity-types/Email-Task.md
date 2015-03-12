![Email Task](Activity-types/Email-Task.png)

An email task is a kind of [[service task]] that sends an e-mail.
This is modelled as a [[service task]] rather than as a BPMN ‘send’ event to make Effektif’s process model easier to understand.
A service task is an appropriate mapping because you can think of sending an email as calling an external ‘email connector’ - a black box service external to the process engine.

Attribute | Type | Description
----------|------|-------------
to addresses | list of text | Email addresses to send the email to.
to users | list of User ID | Effektif users to send the email to.
to groups | list of Group ID | Effektif organisation groups to send the email to.
CC addresses | list of text | Email addresses to CC.
CC users | list of User ID | Effektif users to CC.
CC groups | list of Group ID | Effektif organisation groups to CC.
BCC addresses | list of text | Email addresses to BCC.
BCC users | list of User ID | Effektif users to BCC.
BCC groups | list of Group ID | Effektif organisation groups to BCC.
subject | text | Email subject line.
text body | text | Email plain text body.
HTML body | text | Email HTML body.
attachments | list of File | Email attachments.

### Java API

[`com.effektif.workflow.api.activities.EmailTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/EmailTask.html)

```java
EmailTask activity = new EmailTask()
  .bcc("archive@example.org")
  .bodyText("A new version has been deployed on production.")
  .cc("dev@example.org")
  .fromEmailAddress(new Binding<String>().value("effektif@example.org"))
  .subject("New release")
  .to("releases@example.org").toGroupId("releases");
```

### JSON

```json
{
  "type" : "email",
  "fromEmailAddress" : {
    "value" : "effektif@example.org"
  },
  "toEmailAddresses" : [ {
    "value" : "releases@example.org"
  } ],
  "toGroupIds" : [ {
    "value" : "releases"
  } ],
  "ccEmailAddresses" : [ {
    "value" : "dev@example.org"
  } ],
  "bccEmailAddresses" : [ {
    "value" : "archive@example.org"
  } ],
  "subject" : "New release",
  "bodyText" : "A new version has been deployed on production.",
  "attachments" : [ {
    "value" : {
      "id" : "releaseNotes"
    }
  } ]
}
```

### BPMN XML

```xml
<serviceTask effektif:type="email">
  <extensionElements>
	<effektif:subject value="New release"/>
	<effektif:bodyText>A new version has been deployed on production.</effektif:bodyText>
	<effektif:to value="releases@example.org"/>
	<effektif:to groupId="releases"/>
	<effektif:cc value="dev@example.org"/>
	<effektif:bcc value="archive@example.org"/>
  </extensionElements>
</serviceTask>
```