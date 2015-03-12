After you have designed a workflow and deployed it in the workflow engine, you can run the workflow. Running the process results in tasks and (optionally) cases.

## Tasks

Tasks are like items in a to-do list. A [[user task]] represents some work that someone has to do, and can be assigned to a person. A [[script task]], on the other hand, is code that the workflow engine will execute automatically.

When you execute the workflow, the workflow engine creates a task each time it executes an activity in the workflow. In your application, these tasks might populate to-do lists for their assignees and candidates.

### Subtasks

Tasks exist in a hierarchy; subtasks are just tasks that have a parent task.

### Workflow variable scope

Each task (and subtask) defines a workflow variable scope within the workflow. A workflow variable’s scope is either a task, in the task hierarchy, or the whole workflow.

### Java API

[`com.effektif.workflow.api.task.Task`](http://effektif.github.io/javadoc/com/effektif/workflow/api/task/Task.html)

### Task names

When you execute a workflow, each task created from a [[user task]] has a name that can come from one of three sources, in order of priority:

1. the `UserTask.taskName` property, which is a a text template that can use variables to make a dynamic name, if specified
2. the `UserTask.name` property, which is a fixed display name, if specified
3. the task ID, which is required, otherwise.

## Cases

A software release workflow model, for example, might have users tasks like _Test release_ and _Deploy release_, which happen sequentially. Executing this workflow executes these activities: the workflow engine first creates the task _Test release 4.2_ followed later by _Deploy release 4.2_. For some applications, it is useful to have a representation of the whole _Version 4.2 release_ workflow that isn’t itself a task. This is a _case_.

In Effektif, you can optionally wrap a workflow execution’s tasks in a case. Conceptually, a case is a [collaboration space](http://en.wikipedia.org/wiki/Collaborative_workspace) for one workflow. In the example, each software release is a case, with data like a version number, and tasks that are the actual work. A case is a special kind of top-level task. Unlike tasks and subtasks, cases don’t involve actual work.

### Java API

[`com.effektif.workflow.api.task.Case`](http://effektif.github.io/javadoc/com/effektif/workflow/api/task/Case.html)

# Test

[[_TOC_]]

```html:github:gollum/gollum/master/test/file_view/1_file.txt```

\\\(2^2\\\)


$$2^2$$
\\\[2^2\\\]


{{{{{{ blue-modern
  alice->bob: Test
  bob->alice: Test response
}}}}}}


@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml

