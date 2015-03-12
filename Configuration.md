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

# Configuring MongoDB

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

# Configuring outgoing email server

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