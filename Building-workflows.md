Workflows can be created in three different ways:

1. **Programatically** - included in this open source project, see elsewhere in this documentation.
2. **Importing BPMN** - included in this open source project, see elsewhere in this documentation.
3. **The Effektif online workflow builder** - This requires a free online Effektif developer account.  (Coming soon) At the moment, it's not yet possible to export the workflows you create online.

## Workflow basics

A workflow is composed of activities and transitions.

Activities are performed in the order specified by the transitions.
When a workflow instance starts, all start activities are started.
A start activity is any activity without an incoming transition.

For example this workflow 

![Email Task](images/sequential.workflow.png)

will perform the activities sequential. And the next workflow

![Email Task](images/parallel.workflow.png)

will start all three activities when the workflow instance starts. 

Just like in BPMN, an activity will take all its outgoing transitions when it 
completes like this:

![Email Task](images/parallel.outgoing.transitions.png)

A [[Parallel Gateway]] can be used to merge multiple concurrent paths of execution.

The workflow ends when no more work has to be done.

## BPMN intro videos

These short videos by Thomas Allweyer show the essence of parallel and exclusive gateways.

* [Parallel gateway video (23 secs)](https://www.youtube.com/watch?v=ukW8Grq290o)
* [Exclusive gateway video (38 secs)](https://www.youtube.com/watch?v=SazY-blzclM)

**Other BPMN introductions**:

* http://www.omg.org/bpmn/Documents/Introduction_to_BPMN.pdf
* http://www.temida.si/~bojan/UNG-PIS-2013/Introduction%20to%20BPMN.pdf

## Building workflows in Java

```java
Workflow workflow = new Workflow()
  .sourceWorkflowId("Release")
  .activity("Move open issues", new UserTask()
    .assigneeId("johndoe")
    .transitionToNext())
  .activity("Check continuous integration", new UserTask()
    .transitionToNext())
  .activity("Notify community", new EmailTask()
    .to("releases@example.com")
    .subject("New version released")
    .bodyText("Enjoy!"));
```

Next, 
* Check out the **[[Activity types]]** to learn about the activities you can 
configure in your workflow.
* See how to [deploy and version your workflow|Deploying and versioning workflows].

## Parsing a BPMN workflow

TODO

Next, [deploy and version your workflow|Deploying and versioning workflows].

## Parsing a JSON workflow

TODO

Next, [deploy and version your workflow|Deploying and versioning workflows].
