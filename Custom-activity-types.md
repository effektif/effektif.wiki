You can add your own [[activity types]], which is one way to integrate the workflow engine with your own application. For example, you could implement a user task with a user interface, or a dedicated service task that forms an interface with an external system.

## Implementation overview

To add a custom activity type:

1. Add an API class that extends `com.effektif.workflow.api.workflow.Activity`.
2. Add an implementation class that extends `com.effektif.workflow.impl.activity.AbstractActivityType`
3. Register the implementation class by adding its fully-qualified name to a `META-INF/services/com.effektif.workflow.impl.activity.ActivityType` file.
4. Package the files in a JAR file that the engine will find on the classpath.