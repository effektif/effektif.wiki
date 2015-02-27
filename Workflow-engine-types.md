### MongoDB / Memory workflow engine

```java
Configuration configuration = new MongoMemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

This is the most common engine type for embedded usage.
You deploy your workflows from the classpath into memory.
Only the worfklow instances are stored in the database.

`MongoMemoryConfiguration` stores the workflows in memory (not in the database).  
This means you have to deploy your workflows each time on startup.

Using this configuration, you have to ensure that each deployed workflow 
contains an ID.  

### MongoDB workflow engine

```java
// by default it's localhost, 27017
Configuration configuration = new MongoConfiguration()
  .server("db1.example.com")
  .server("db2.example.com");
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

This engine stores both the workflows and the workflow instances 
in the database.

The MongoDB workflow engine is stateless, which means you can 
run multiple workflow engines at the same time on the same 
MongoDB database.  Executable workflows are cached in memory 
and only reloaded from the database after restarting a workflow engine.   

### Test workflow engine

```java
Configuration configuration = new TestConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

The test configuration is based on the in-memory configuration
and ensures that all asynchronous work is performed synchronously.
This way, tests can rely on work being done without dealing 
with concurrency. 

### In-memory workflow engine

```java
Configuration configuration = new MemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

The in-memory configuration uses maps as storage.
No serialisation or deserialisation is performed. 
