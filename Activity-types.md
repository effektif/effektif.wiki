An activity is part of a workflow model that corresponds to a workflow task when executing the workflow. The activity types are the different kinds of tasks that Effektif supports. Some of these activity types are standard BPMN activities.

* [[User Task]]
* [[Script Task]]
* [[Email Task]]
* [[Call Activity]]
* [[Embedded Subprocess]]
* [[Adapter Activity]] *(pre-alpha)*
* [[Receive Task]] *(pre-alpha)*

* [[End Event]]
* [[Start Event]]

* [[Exclusive Gateway]]
* [[Parallel Gateway]]

Some attributes are common to all activity types

Attribute | Type | Description
----------|------|-------------
id | text | Unique ID, corresponding to the BPMN ID
name | text | Task name as used in the process model
description | text | Explanation of the task, corresponding to BPMN ‘documentation’

### Java API

[`com.effektif.workflow.api.activities`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/package-summary.html)
