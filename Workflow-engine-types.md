### In memory configuration

The in-memory configuration uses maps as storage.
No serialization / deserialization is performed. 

```java
Configuration configuration = new MemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

### Test configuration

The test configuration derives from the in-memory configuration
and ensures that all asynchronous work is performed synchronous.
This way, tests can rely on work being done without dealing 
with concurrency. 

```java
Configuration configuration = new TestConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

### MongoDB configuration

```java
// by default it's localhost, 27017
Configuration configuration = new MongoConfiguration()
  .server("db1.example.com")
  .server("db2.example.com");
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

### MongoDB / Memory configuration

This is an option for embedded usage where you want to deploy
your workflows on the classpath.

MongoMemoryConfiguration derives from the MongoConfiguration and 
stores the workflows in memory (not in the database).  This means you 
have to deploy your workflows each time on startup.

Using this configuration, you have to ensure that the deployed workflows 
contain an id.  

```java
Configuration configuration = new MongoMemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```
