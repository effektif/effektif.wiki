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
  .description("Form description")
  .field(new FormField()
    .id("f1")
    .name("The first field in the form")
    .binding("v1"));
UserTask activity = new UserTask("smokeTest")
  .name("Smoke test")
  .candidateGroupId("dev")
  .form(form)
  .duedate(RelativeTime.hours(1))
  .reminder(RelativeTime.hours(2))
  .reminderRepeat(RelativeTime.minutes(30))
  .escalate(RelativeTime.hours(4))
  .escalateTo(new Binding().value(new UserId("bofh")));
```

### JSON

```json
{
  "type" : "userTask",
  "id" : "smokeTest",
  "name" : "Smoke test",
  "candidateIds" : [ {
    "value" : "dev"
  } ],
  "form" : {
    "description" : "Try to break stuff!",
    "buttons" : [ "Pass", "Fail" ],
    "fields" : [ {
      "key" : "tester",
      "name" : "Tester",
      "readOnly" : false,
      "required" : false,
      "type" : {
        "id" : "text"
      }
    } ]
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
    "value" : "bofh"
  }
}
```

### BPMN XML

```xml
<userTask id="smokeTest" name="Smoke test">
  <extensionElements>
    <effektif:assignee userId="42"/>
    <effektif:candidate userId="42"/>
    <effektif:candidate userId="43"/>
    <effektif:candidate groupId="44"/>
  </extensionElements>
</userTask>
```

