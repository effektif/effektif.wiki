Sometimes, a workflow defines work for a collection, such as a software release process that requires a deployment step for each server in a cluster. In the workflow model, you might model this with a `servers` variable that contains a list of server names. When you execute the workflow, you need to create a `Deploy release` task for each server in the list.

In Effektif, several [[activity types]] support this case with _multi-instance_ model semantics:

* [[Adapter Activity]]
* [[Call Activity]]
* [[Email Task]]
* [[User Task]]

## Creating multi-instance tasks

You can add multi-instance tasks to your workflow using the Java API, as shown in the following example.

```java
Workflow workflow = new Workflow()
  .variable("servers", new ListType(new TextType())) // 1
  .activity("deploy-release", new UserTask() // 2
    .taskName("Deploy on {{serverName}}") // 3
    .multiInstance(new MultiInstance() // 4
      .valuesExpression("servers") // 5
      .variable("serverName", new TextType()))); // 6
```

This example constructs a workflow as follows.

1. `variable` adds the `servers` workflow variable, which will store a list of server names.
2. `activity` adds a [[user task]] with the ID `deploy-release `.
3. `taskName` sets the name that will be used for the tasks that the workflow engine will create for the user task activity. This name is a template that uses the `serverName` variable in the name.
4. `multiInstance` configures the user task to generate a new task for every value in the list…
5. `valuesExpression` specifies that list, by reference to the `servers` workflow variable added earlier.
6. `variable` declares the `serverName` variable within the local scope of each user task instance.
