![Email Task](Activity-types/Email-Task.png)

An email task is a kind of [[service task]] that sends an e-mail.
This is modelled as a [[service task]] rather than as a BPMN ‘send’ event to make Effektif’s process model easier to understand.
A service task is an appropriate mapping because you can think of sending an email as calling an external ‘email connector’ - a black box service external to the process engine.

Attribute | Type | Description
----------|------|-------------
to addresses | list of text bindings | Email addresses to send the email to.
to users | list of User ID bindings | Effektif users to send the email to.
to groups | list of Group ID bindings | Effektif organisation groups to send the email to.
CC addresses | list of text bindings | Email addresses to CC.
CC users | list of User ID bindings | Effektif users to CC.
CC groups | list of Group ID bindings | Effektif organisation groups to CC.
BCC addresses | list of text bindings | Email addresses to BCC.
BCC users | list of User ID bindings | Effektif users to BCC.
BCC groups | list of Group ID bindings | Effektif organisation groups to BCC.
subject | text value | Email subject line.
text body | text value | Email plain text body.
HTML body | text value | Email HTML body.
attachments | list of File bindings | Email attachments.

### Java API

[`com.effektif.workflow.api.activities.EmailTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/EmailTask.html)

```java
EmailTask activity = new EmailTask()
  .id("sendEmail")
  .name("Announce release")
  .description("Announce the new software release.")
  .from("effektif@example.org")
  .to("releases@example.org")
  .toExpression("v1.email")
  .toUserId(userId(0))
  .toGroupId(groupId(0))
  .cc("Developers <dev@example.org>")
  .ccUserId(userId(1))
  .ccGroupId(groupId(1))
  .bcc("archive@example.org")
  .bccUserId(userId(2))
  .bccGroupId(groupId(2))
  .subject("New release")
  .bodyText("A new version has been deployed on production.")
  .bodyHtml("<b>A new version has been deployed on production.</b>")
  .attachment(new FileId(fileId()));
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
  }, {
    "expression" : "v1.email"
  } ],
  "toUserIds" : [ {
    "value" : "alice"
  } ],
  "toGroupIds" : [ {
    "value" : "dev"
  } ],
  "ccEmailAddresses" : [ {
    "value" : "Developers <dev@example.org>"
  } ],
  "ccUserIds" : [ {
    "value" : "ben"
  } ],
  "ccGroupIds" : [ {
    "value" : "ops"
  } ],
  "bccEmailAddresses" : [ {
    "value" : "archive@example.org"
  } ],
  "bccUserIds" : [ {
    "value" : "charlie"
  } ],
  "bccGroupIds" : [ {
    "value" : "testing"
  } ],
  "subject" : "New release",
  "bodyText" : "A new version has been deployed on production.",
  "bodyHtml" : "<b>A new version has been deployed on production.</b>",
  "attachmentFileIds" : [ {
    "value" : "file-attachment"
  } ],
  "id" : "sendEmail",
  "name" : "Announce release",
  "description" : "Announce the new software release."
}
```

### BPMN XML

```xml
<serviceTask effektif:type="email" id="sendEmail" name="Announce release">
  <documentation>Announce the new software release.</documentation>
  <extensionElements>
	<effektif:fromEmailAddress value="effektif@example.org"/>
	<effektif:toEmailAddress value="releases@example.org"/>
	<effektif:toEmailAddress expression="v1.email"/>
	<effektif:toUserId value="alice"/>
	<effektif:toGroupId value="dev"/>
	<effektif:ccEmailAddress value="Developers &lt;dev@example.org&gt;"/>
	<effektif:ccUserId value="ben"/>
	<effektif:ccGroupId value="ops"/>
	<effektif:bccEmailAddress value="archive@example.org"/>
	<effektif:bccUserId value="charlie"/>
	<effektif:bccGroupId value="testing"/>
	<effektif:subject>New release</e:subject>
	<effektif:bodyText>A new version has been deployed on production.</e:bodyText>
	<effektif:bodyHtml><![CDATA[<b>A new version has been deployed on production.</b>]]></e:bodyHtml>
	<effektif:attachmentFileId value="file-attachment"/>
  </extensionElements>
</serviceTask>
```