![User task](Activity-types/User-Task.png)

A user task (also called a human task) is work performed by a person who participates in a workflow. In Effektif, a user task includes a form definition, for user tasks that include entering or updating data.

Attribute | Type | Description
----------|------|-------------
assignee | User ID binding | User who has been assigned to complete this task.
candidate | User ID binding | User who is a candidate for being the assignee; can be used to allow users to pick tasks to work on.
candidate group | Group ID binding | Organisation group (defined separately from the process) that contains candidates.
form | Form value | Collection of fields that a user can fill in; can be used for a user task’s user interface.
due date | interval value | Deadline for completing the task; can be used for sorting task lists.
reminder | interval value | When to send the assignee a reminder to complete the task; can be used for sending notifications.
reminder repeat | interval value | When to send repeated reminders; can be used for follow-up notifications.
escalation | interval value | When to escalate the task by assigning the task to another user.
escalate to | User ID binding | User to assign the task to when escalating.
task name | text value | Used to generate the display name of each workflow, also used if the base activity type name is not specified

### Java API

[`com.effektif.workflow.api.activities.UserTask`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/UserTask.html)

```java
Form form = new Form()
  .description("Test results & comments")
  .field(new FormField().id("f1").name("Test summary").bindingExpression("v1"));
UserTask activity = new UserTask()
  .id("smokeTest")
  .name("Smoke test")
  .description("Quick check to make sure it isn’t obviously broken.")
  .taskName("Release version {{version}}")
  .assigneeId(userId())
  .candidateGroupId(groupId())
  .form(form)
  .duedate(RelativeTime.hours(1))
  .reminder(RelativeTime.hours(2))
  .reminderRepeat(RelativeTime.minutes(30))
  .escalate(RelativeTime.hours(4))
  .escalateTo(new Binding().value(new UserId(userId())));
```

### JSON

```json
{
  "type" : "userTask",
  "taskName" : "Release version {{version}}",
  "assigneeId" : {
    "value" : "alice"
  },
  "candidateGroupIds" : [ {
    "value" : "dev"
  } ],
  "form" : {
    "fields" : [ {
      "binding" : {
        "expression" : "v1"
      },
      "id" : "f1",
      "name" : "Test summary"
    } ],
    "description" : "Test results & comments"
  },
  "duedate" : {
    "time" : 1,
    "unit" : "hours"
  },
  "reminder" : {
    "time" : 2,
    "unit" : "hours"
  },
  "reminderRepeat" : {
    "time" : 30,
    "unit" : "minutes"
  },
  "escalate" : {
    "time" : 4,
    "unit" : "hours"
  },
  "escalateToId" : {
    "value" : "alice"
  },
  "id" : "smokeTest",
  "name" : "Smoke test",
  "description" : "Quick check to make sure it isn’t obviously broken."
}
```

### BPMN XML

```xml
<userTask id="smokeTest" name="Smoke test">
  <documentation>Quick check to make sure it isn’t obviously broken.</documentation>
  <extensionElements>
	<effektif:assigneeId value="alice"/>
	<effektif:candidateGroupId value="dev"/>
	<effektif:dueDate after="1 hours"/>
	<effektif:reminder after="2 hours"/>
	<effektif:reminderRepeat after="30 minutes"/>
	<effektif:escalate after="4 hours"/>
	<effektif:escalateToId value="alice"/>
	<effektif:taskName value="Release version {{version}}"/>
	<effektif:form>
	  <effektif:description>Test results &amp; comments</e:description>
	  <effektif:field id="f1" name="Test summary" expression="v1"/>
	</e:form>
  </extensionElements>
</userTask>
```

