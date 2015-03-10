This page lists the different workflow engine configurations and explain 
the strategies how how to deploy and update workflows. 

### Mongo-memory configuration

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

### Mongo configuration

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

### Test configuration

```java
Configuration configuration = new TestConfiguration();
```

The test configuration is based on the in-memory configuration
and ensures that all asynchronous work is performed synchronously.
This way, tests can rely on work being done without dealing 
with concurrency. 

### In-memory workflow engine

```java
Configuration configuration = new MemoryConfiguration();
```

The in-memory configuration uses maps as storage.
No serialisation or deserialisation is performed. 
