## 1. Maven dependency

*This release is going to be published on the Central Repository
in one of the next days.  Till that time, you'll have to checkout 
and build the sources yourself to get the libraries in your local 
maven repository. See [[Building the sources]]*    

Declare this dependency in your pom.xml to get started:

```xml
<dependency> 
  <groupId>com.effektif</groupId>
  <artifactId>effektif-mongo</artifactId>
  <version>3.0.0-alpha1</version>
</dependency>
```

If you only need the in-memory workflow engine, a dependency on the `effektif-workflow-impl` artifact is sufficient.

# 2. Configuring the workflow engine

The configuration and services are thread-safe, global objects. 
You typically create these at application boot time 
and reuse the same objects for all requests.
You can put these objects in static member fields.

```java
Configuration configuration = new MemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

`MemoryConfiguration` - used above - is ideal for writing tests.

`MongoConfiguration` connects to a MongoDB database:

```java
Configuration configuration = new MongoConfiguration()
  .server("db1.example.com") // by default it's localhost, 27017
  .server("db2.example.com") 
  .authentication("username", "password", "database")
  .databaseName("databasename");
```

`MongoConfiguration` stores workflows and workflow instances
in the MongoDB database.

Effektif also has more interesting configurations,
such as `MongoMemoryConfiguration`,
which keeps the workflows in memory 
and stores the workflow instances in the database.
You can use this to maintain your workflows in your Java code source. 

See [[Workflow engine types]] 
for more information about workflow engine types 
and their workflow deployment strategies.

# 3. Deploying a workflow

Before workflow instances can be started, 
you have to deploy the workflow in the engine.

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

See [[Building workflows]] 
for more information on what you can do in workflows and 
how to build them.

See [[Workflow engine types]] 
for an overview of he workflow deployment strategies,
which depend on the type of workflow engine configuration.

# 4. Starting a workflow instance

```java
WorkflowInstance workflowInstance = workflowEngine
    .start(new TriggerInstance()
      .workflowId(workflowId));
```

If there is no trigger defined in the workflow, 
here’s how you can set variables when starting the workflow instance:

```java
WorkflowInstance workflowInstance = workflowEngine
    .start(new TriggerInstance()
      .workflowId(workflowId)
      .data("v1", "hello");
```

# 5. Getting the task list

```java
List<Task> tasks = taskService.findTasks(new TaskQuery()
  .open()
  .taskAssigneeId("johndoe"));
```

# 6. Completing a task

```java
taskService.completeTask(task.getId());
```