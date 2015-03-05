After you have designed a workflow and deployed it in the workflow engine, you can run the workflow. Running the process results in tasks and (optionally) cases.

## Tasks

Tasks are like items in a to-do list. A [[user task]] represents some work that someone has to do, and can be assigned to a person. A [[script task]], on the other hand, is code that the workflow engine will execute automatically.

When you execute the workflow, the workflow engine creates a task each time it executes an activity in the workflow. In your application, these tasks might populate to-do lists for their assignees and candidates.

## Subtasks

Tasks exist in a hierarchy.

## Cases

You can optionally wrap a workflow execution’s tasks in a _case_.

A case is a special kind of top-level task. Unlike tasks and subtasks, cases don’t involve actual work.

> TODO: describe the functionality you would build with a case
