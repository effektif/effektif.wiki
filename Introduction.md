## Why do I need a workflow engine?

**Events and reactive programming**:
In business applications, there is often a high level flow that explains 
the relation between events.  E.g. after a user approves an invoice, the 
invoice should be uploaded to a document management system. Once the 
document management system sends an event that the PDF is ready, an email 
should be sent.  A workflow allows you to express the high level execution 
flow as a diagram.  Executing a workflow delivers much cleaner architecture 
compared to all the webhooks and individually coded reactions.  During wait 
states, when a workflow is waiting for an event, it can be persisted and
 continued later without consuming CPU or blocking threads in the meantime.

**Diagram**:
Workflows are expressed in a flowchart-like diagram.  We use the most 
common standard [BPMN](http://www.omg.org/spec/BPMN/2.0/).  Such a diagram 
makes it much easier to get the bigger picture of what you're implementing.
This helps not only you as a developer, but this diagram is also helpful 
when communicating with other stakeholders.

**Persistent timers**:
Not many technologies offer persistent timers.
Using Effektif, timers can be associated with activities and phases.  
This is much more convenient compared to getting a callback and having 
to figure out yourself in code what needs to happen next and what needs 
to be skipped.  

**Coordinate task flows**:
It's very common to manage a task list as part of a business application.
Coordinating tasks in flows is one of the most common use cases for Effektif.  
Effektif includes a task list and a user task activity to put tasks 
as part of workflows.  
  
## Why we created Effektif

**Persistence strategy**: 
Workflows increasingly interact with cloud services or micro services
over REST APIs. Those services don’t participate in transactions. The engine
needs to save its state before each activity is executed.

**Pluggable persistence**: 
To start with, for our cloud hosted solution, we use MongoDB for horizontal scalability.
Our engine is unique because it separates persistence from the core engine.
Advanced users can even plug in their own persistence.

**Simpler concepts**
Effektif tracks the runtime state of workflows using nested activity instances.
This is a lot easier to understand compared to a token-based approach.  And it 
also fits nice in document databases.

# Feature highlights

* Create workflows in Java, JSON, BPMN or with our online workflow builder (coming soon).
* Specify flows including user tasks and other wait states 
* Keeps track of workflow instances state, position in the diagram and data
* Easy configuration of reminders, escalations and other persistent timers 
* Intuitive, fluent Java API & REST API
* Apache 2.0 license

## Example

Here's what a workflow could look like:

![Example diagram](images/diagram.png?raw=true "Workflow diagram")

Here's how you can create this workflow in Java:

```java
// Create a workflow
Workflow workflow = new Workflow()
  .sourceWorkflowId("Release")
  .activity("Move open issues", new UserTask()
    .transitionToNext())
  .activity("Check continuous integration", new UserTask()
    .transitionToNext())
  .activity("Notify community", new EmailTask()
    .to("releases@example.com")
    .subject("New version released")
    .bodyText("Enjoy!"));
```

The workflow model can be easily converted to/from JSON:
```json
{
  "id" : "25077976-bd66-432e-a269-68de86ad78b7",
  "activities" : [ {
    "type" : "userTask",
    "id" : "Move open issues"
  }, {
    "type" : "userTask",
    "id" : "Check continuous integration"
  }, {
    "type" : "email",
    "id" : "Notify community",
    "toEmailAddresses" : [ {
      "value" : "releases@example.com"
    } ],
    "subject" : "New version released",
    "bodyText" : "Enjoy!"
  } ],
  "transitions" : [ {
    "from" : "Move open issues",
    "to" : "Check continuous integration"
  }, {
    "from" : "Check continuous integration",
    "to" : "Notify community"
  } ],
  "sourceWorkflowId" : "Release",
  "createTime" : "2015-03-10T13:53:09.396"
}
```

or BPMN:
```xml
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:effektif="effektif.com:1">
  <process id="Release">
    <userTask id="Move open issues"/>
    <userTask id="Check continuous integration"/>
    <serviceTask id="Notify community" effektif:type="email">
      <extensionElements>
        <effektif:subject value="New version released"/>
        <effektif:bodyText>Enjoy!</effektif:bodyText>
        <effektif:to value="releases@example.com"/>
      </extensionElements>
    </serviceTask>
    <sequenceFlow sourceRef="Move open issues" targetRef="Check continuous integration"/>
    <sequenceFlow sourceRef="Check continuous integration" targetRef="Notify community"/>
  </process>
</definitions>
```

The workflow engine can execute these workflows.  Here's how you start a new workflow instance: 

```java
WorkflowInstance workflowInstance = workflowEngine
  .start(new TriggerInstance()
    .workflowId(workflowId));
```

The workflow engine includes a task service that you can use 
in your app to create task lists for people. 

```java 
List<Task> tasks = taskService.findTasks(new TaskQuery());
assertEquals("Move open issues", tasks.get(0).getName());
assertEquals(1, tasks.size());
```

