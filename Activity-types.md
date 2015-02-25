An activity is part of a process definition that corresponds to a workflow task when executing the process. The activity types are the different kinds of tasks that Effektif supports. Some of these activity types are standard BPMN activities.

## User task

![User task](https://github.com/effektif/effektif-oss/wiki/activity-types/UserTask.png)

A user task (also called a human task) is work performed by a person who participates in a workflow. In Effektif, a user task includes a form definition, for user tasks that include entering or updating data.

Attribute | Description
----------|------------
assignee | User who has been assigned to complete this task.
candidate | User who is a candidate for being the assignee; can be used to allow users to pick tasks to work on.
candidate group | Organisation group (defined separately from the process) that contains candidates.
form | Collection of fields that a user can fill in; can be used for a user task’s user interface.
due date | Deadline for completing the task; can be used for sorting task lists.
reminder | When to send the assignee a reminder to complete the task; can be used for sending notifications.
reminder repeat | When to send repeated reminders; can be used for follow-up notifications.
escalation | When to escalate the task by assigning the task to another user.
escalate to | User to assign the task to when escalating.

Java API: `com.effektif.workflow.api.activities.UserTask`

BPMN XML:

```xml
<userTask id="approveRequest" name="Approve vacation request">
  <extensionElements>
    <effektif:assignee userId="42"/>
    <effektif:candidate userId="42"/>
    <effektif:candidate userId="43"/>
    <effektif:candidate groupId="44"/>
  </extensionElements>
</userTask>
```