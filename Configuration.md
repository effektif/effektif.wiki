To configure the runtime workflow engine, programmatically create a `com.effektif.workflow.api.Configuration` implementation. From 
the configuration, you can get the `WorkflowEngine`, `TaskService` 
and all other interfaces you need. 

The configuration and services are thread-safe, global objects. 
You typically create these at application boot time 
and reuse the same objects for all requests.
You can put these objects in static member fields.

For example

```java
Configuration configuration = new MemoryConfiguration();
WorkflowEngine workflowEngine = configuration.getWorkflowEngine();
TaskService taskService = configuration.getTaskService();
```

See [[Workflow engine types]] for all the possible prebuilt configurations 
and deployment options.

Effektif does not use configuration files, such as XML. Instead, you would typically use your own configuration class that extends one of the existing configurations, such as `MongoConfiguration`. 

To use a configuration:

1. create a configuration instance using its constructor
2. call `Configuration.get` to access service configurations and set their configuration properties
3. use the configuration instance to access the workflow engine and run workflows.

You can use your own preferred mechanism to externalise configuration values instead of hard-coding them, such as reading environment variables and using a properties file to specify defaults.


This page lists the different workflow engine configurations and explain 
the strategies how how to deploy and update workflows. 

# Mongo-memory configuration

```java
Configuration configuration = new MongoMemoryConfiguration()
  .server("db1.example.com")
  .server("db2.example.com")
  .databaseName("databasename")
  .authentication("username", "password", "database");
  
// deploy your workflows when your app boots up
```

This is an interesting type for embedded usage.
The workflows are stored in memory and and workflow instances are stored in the database. 
You can maintain your workflows defined in your Java code and deploy 
from there into memory.

When using `MongoMemoryConfiguration` you have to deploy your workflows each time 
on startup of your application as indicated in the code comment.

Using this configuration, you have to ensure that each deployed workflow 
contains an ID.

# Mongo configuration

```java
Configuration configuration = new MongoConfiguration()
  .server("db1.example.com")
  .server("db2.example.com")
  .databaseName("databasename")
  .authentication("username", "password", "database");
```

This engine stores both the workflows and the workflow instances 
in the database.

The MongoDB workflow engine is stateless, which means you can 
run multiple workflow engines in a cluster at the same time on 
the same MongoDB database.  Executable workflows are cached in memory 
and only reloaded from the database after restarting a workflow engine
or after the workflow cache evicted them.   

# Test configuration

```java
Configuration configuration = new TestConfiguration();
```

The test configuration is based on the in-memory configuration
and ensures that all asynchronous work is performed synchronously.
This way, tests can rely on work being done without dealing 
with concurrency. 

# In-memory configuration

```java
Configuration configuration = new MemoryConfiguration();
```

The in-memory configuration uses maps as storage.
No serialisation or deserialisation is performed. 


# Configuring outgoing email server

For example, to send outgoing mail via the GMail SMTP server:

```java
Configuration configuration = new MemoryConfiguration();
configuration.get(EmailServiceImpl.class)
  // by default, localhost and port 25 are configured
  .host("smtp.gmail.com") // overwrite the default server
  .ssl() // also sets the port to the default ssl port 465 
  .tls() // also sets the port to the default tls port 587
  .connectionTimeoutSeconds(34523523l)
  .authenticate("youraccount@gmail.com", "***");
```

