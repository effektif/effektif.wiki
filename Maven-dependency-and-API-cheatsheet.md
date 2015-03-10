## 1. Maven dependency

TODO publish the release on maven central

Declare this dependency in your pom.xml to get started:

```xml
<dependency> 
  <groupId>com.effektif</groupId>
  <artifactId>effektif-mongo</artifactId>
  <version>3.0.0-alpha1-SNAPSHOT</version>
</dependency>
```

If you only need the in memory workflow engine, a dependency on artifactId `effektif-workflow-impl` is sufficient.

### 2. Configure the workflow engine

The configuration and services are thread-safe, global objects. 
You typically create these at boot time of your application and reuse 
the same objects for all requests.  You can put these objects in 
static member fields.

```java
Configuration configuration = new MemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

The __memory configuration__ used above is ideal for writing tests.

The __ mongo configuration__ will connect to a MongoDB 

```java
Configuration configuration = new MongoConfiguration()
  .server("db1.example.com") // by default it's localhost, 27017
  .server("db2.example.com") 
  .authentication("username", "password", "database")
  .databaseName("databasename");
```

The mongo configuration above stores workflows and workflow instances
in the MongoDB.  

Effektif also has more interesting configurations like the 
`MongoMemoryConfiguration`: That one keeps the workflows in memory 
and stores the workflow instances in the database.  This way 
you can maintain your workflows in your Java code source. 

For more information about workflow engine types and the related 
strategies to deploy workflows, see __[[Workflow engine types]]__

### 3. Deploy a workflow

Before workflow instances can be started, the workflow has to be deployed 
in the engine.

```java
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

String workflowId = workflowEngine
  .deployWorkflow(workflow)
  .checkNoErrorsAndNoWarnings()
  .getWorkflowId();
```

For more information on what you can do in workflows and 
how to build them, see __[[Building workflows]]__

The strategy of when to deploy workflows depends on the type of workflow 
engine configuration.  For an overview of the different strategies, 
see __[[Workflow engine types]]__

### 4. Starting a workflow instance

```java
WorkflowInstance workflowInstance = workflowEngine
    .start(new TriggerInstance()
      .workflowId(workflowId));
```

If there is no trigger defined in the workflow, here's how you 
can set values for the variables when starting the workflow instance.

```java
WorkflowInstance workflowInstance = workflowEngine
    .start(new TriggerInstance()
      .workflowId(workflowId)
      .data("v1", "hello");
```

### 5. Getting the task list

```java
List<Task> tasks = taskService.findTasks(new TaskQuery()
  .open()
  .taskAssigneeId("johndoe"));
```

### 6. Completing a task

```java
taskService.completeTask(task.getId());
```