An activity is part of a workflow model that corresponds to a workflow task when executing the workflow. The activity types are the different kinds of tasks that Effektif supports. Some of these activity types are standard BPMN activities.

* [[Call Activity]]
* [[Embedded Subprocess]]
* [[Adapter Activity]] *(pre-alpha)*
* [[Receive Task]] *(pre-alpha)*

Events:

* [[End Event]]
* [[Start Event]]

Gateways:

* [[Exclusive Gateway]]
* [[Parallel Gateway]]

You can also add your own [[custom activity types]] to integrate with other systems.

### Attributes

Each activity type has a number of attributes, with different types, that are mapped to both Java and JSON types. In the Java API, each attribute is either a simple value, or a [`Binding`](http://effektif.github.io/javadoc/com/effektif/workflow/api/workflow/Binding.html), which can either be a value or an [[expression|Expressions]].

Some attributes are common to all activity types:

Attribute | Type | Description
----------|------|-------------
id | text | Unique ID, corresponding to the BPMN ID
name | text | Task name as used in the process model
description | text | Explanation of the task, corresponding to BPMN ‘documentation’

### Java API

[`com.effektif.workflow.api.activities`](http://effektif.github.io/javadoc/com/effektif/workflow/api/activities/package-summary.html)