You can add your own [[activity types]], which is one way to integrate the workflow engine with your own application. For example, you could implement a user task with a user interface, or a dedicated service task that forms an interface with an external system.

## Implementation overview

To add a custom activity type:

1. Add an API class that extends `com.effektif.workflow.api.workflow.Activity`.
2. Add an implementation class that extends `com.effektif.workflow.impl.activity.AbstractActivityType`
3. Register the implementation class by adding its fully-qualified name to a `META-INF/services/com.effektif.workflow.impl.activity.ActivityType` file.
4. Package the files in a JAR file that the engine will find on the classpath.

## Adding an API class

An activity type’s ‘API class’ corresponds to an activity in a process model. This is the class that extends `com.effektif.workflow.api.workflow.Activity` to provide a public API for the activity type’s model. This API provides access to the activity configuration that is part of the process model, typically via JavaBean properties.

The API class may also override the default BPMN serialisation to persist its properties.

## Adding an implementation class

An activity type’s ‘implementation class’ corresponds handles the activity’s execution in the workflow engine runtime. This class ‘parses’ the activity configuration from an API class instance and the input data from the workflow execution. The implementation class uses the result to execute the activity.

## Registering the implementation class

To use a custom activity type, you have to register its implementation class so the Effektif workflow engine can load it using the Java [Service Loader](http://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html) API.

To register with the service loader, add the implementation class’ fully qualified name to a `META-INF/services/com.effektif.workflow.impl.activity.ActivityType` file.
