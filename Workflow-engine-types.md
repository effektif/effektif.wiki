### In-memory workflow engine

```java
Configuration configuration = new MemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

The in-memory configuration uses maps as storage.
No serialization / deserialization is performed. 

### Test workflow engine

```java
Configuration configuration = new TestConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

The test configuration derives from the in-memory configuration
and ensures that all asynchronous work is performed synchronous.
This way, tests can rely on work being done without dealing 
with concurrency. 

### MongoDB workflow engine

```java
// by default it's localhost, 27017
Configuration configuration = new MongoConfiguration()
  .server("db1.example.com")
  .server("db2.example.com");
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

The MongoDB workflow engine is stateless.  Meaning you can 
run multiple workflow engines at the same time on the same 
MongoDB database.  Executable workflows are cached in memory 
and only re-loaded after restarting a workflow engine.   

### MongoDB / Memory workflow engine

```java
Configuration configuration = new MongoMemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

This is an option for embedded usage where you want to deploy
your workflows on the classpath.

MongoMemoryConfiguration derives from the MongoConfiguration and 
stores the workflows in memory (not in the database).  This means you 
have to deploy your workflows each time on startup.

Using this configuration, you have to ensure that the deployed workflows 
contain an id.  
