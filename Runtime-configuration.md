To configure the runtime workflow engine, programmatically create a `com.effektif.workflow.api.Configuration` implementation. You would typically use your own configuration class that extends one of the existing configurations, such as `MongoConfiguration`.

You can use your own preferred mechanism to externalise configuration values instead of hard-coding them, such as reading environment variables and using a properties file to specify defaults.

* [[Email configuration]]
