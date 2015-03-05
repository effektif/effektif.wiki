To configure the runtime workflow engine, programmatically create a `com.effektif.workflow.api.Configuration` implementation. Effektif does not use configuration files, such as XML. Instead, you would typically use your own configuration class that extends one of the existing configurations, such as `MongoConfiguration`. To use a configuration:

1. create a configuration instance using its constructor
2. call `Configuration.get` to access service configurations and set their configuration properties
3. use the configuration instance to access the workflow engine and run workflows.

You can use your own preferred mechanism to externalise configuration values instead of hard-coding them, such as reading environment variables and using a properties file to specify defaults.

## Provided configurations

* `MongoConfiguration` - uses MongoDB for persistence
* `MemoryConfiguration` - stores everything in memory (in hash maps) instead of using external persistence
* `TestConfiguration` - a `MemoryConfiguration` that executes workflows synchronously for deterministic behaviour, and uses `TestEmailService`, which stores ‘sent’ mails in memory for later inspection instead of actually sending them

## Service configuration

* [[Email configuration]]