An activity is part of a process definition that corresponds to a workflow task when executing the process. The activity types are the different kinds of tasks that Effektif supports. Some of these activity types are standard BPMN activities.

## User task

A user task (also called a human task) is work performed by a person who participates in a workflow. In Effektif, a user task includes a form definition, for user tasks that include entering or updating data.

Java API: `com.effektif.workflow.api.activities.UserTask`

BPMN XML:

    <userTask id="prepare" name="Prepare software release">
      <extensionElements>
        <effektif:assignee userId="42"/>
        <effektif:candidate userId="42"/>
        <effektif:candidate userId="43"/>
        <effektif:candidate groupId="44"/>
      </extensionElements>
    </userTask>
