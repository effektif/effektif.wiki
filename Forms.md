When you model a workflow, 
it is common to specify variables - typed data - 
that can be provided when starting a process or completing a user task.
In Effektif, both form triggers and [[user tasks|User task]] can contain forms.

The form only specifies the structure, as a list of form fields.
When you execute a workflow, 
a _form instance_ will contain the actual field values.
These fields are used to update workflow variables.

## Form fields

A form is essentially a list of fields. Each form field has:

* a unique key
* a name, intended to be used as a display name, or label
* a data type, e.g. text or number
* a flag for whether the field value will be read-only
* a flag for whether a field value is required.

A field is like a data declaration without an actual value, 
which is stored in a _form instance_ when you execute a workflow.

## Decisions

It is common for a user task to include a decision,
such as _Approve_ or _Reject_ in an approval workflow.
Making the decision means choosing one of the options to complete the user task.
This decision is used to choose which path to take at a subsequent [[exclusive gateway]].

In Effektif, the result of the decision is to set a variable to one of the two values -
`Approve` or `Reject`.
This decision is modelled in a form as a form field,
which is intended to model a choice from multiple options,
where that choice is an action that is required to complete the task.

## Java API

[`com.effektif.workflow.api.form.Form`](http://effektif.github.io/javadoc/com/effektif/workflow/api/form/Form.html)  
[`com.effektif.workflow.api.form.FormField`](http://effektif.github.io/javadoc/com/effektif/workflow/api/form/FormField.html)  
[`com.effektif.workflow.api.form.FormInstance`](http://effektif.github.io/javadoc/com/effektif/workflow/api/form/FormInstance.html)  
[`com.effektif.workflow.api.triggers.FormTrigger`](http://effektif.github.io/javadoc/com/effektif/workflow/api/triggers/FormTrigger.html)

In the Java API, you can construct a `Form` instance and add it to a `FormTrigger` or `UserTask`.
However, it is more convenient to specify the form by referencing the variables.
When the forms are rendered, the engine will resolve the field name and types from the variable.

The following examples show forms for a software release process
that has two variables with IDs `version` and `releaseDate`,
which correspond to text and date fields, respectively.

Specify a form in Java:

```java
Form form = new Form()
  .description("Software release summary")
  .field("version")
  .field(new FormField()
    .binding("releaseDate")
    .readOnly()
    .required());
```

Create a workflow with a form trigger, 
by constructing the `FormField` explicitly:

```java
Workflow workflow = new Workflow()
  .variable("version", new NumberType())
  .trigger(new FormTrigger()
    .field(new FormField()
      .id("versionField")
      .name("Version number")
      .binding("version")));
```

This is equivalent to the following example, 
which creates the form field by referencing the variable with ID `version`:

```java
Workflow workflow = new Workflow()
  .variable(new Variable()
    .id("version")
    .name("Version number")
    .type(new TextType()))
  .trigger(new FormTrigger()
    .field("version"));
```

Start a workflow, passing a `FormInstance` with a field value,
which sets a variable:

```java
WorkflowInstance workflowInstance = start(workflow,
  new FormInstance().value("versionField", 5));
```

Add a decision to a form trigger,
with _Approve_ and _Reject_ options
that could be rendered as form submit buttons:

```java
Workflow workflow = new Workflow()
  .variable("reviewResult", new DecisionType()
    .option("Approve")
    .option("Reject"))
  .trigger(new FormTrigger()
    .field("reviewResult"));
```


## JSON API

Specify a form in JSON:

```json
{
  "description" : "Form description",
  "fields" : [ {
    "binding" : {
      "expression" : "version"
    }
  }, {
    "binding" : {
      "expression" : "releaseDate"
    }
  } ]
}
```


## BPMN XML

```xml
<e:form>
   <e:description>Provide release information.</e:description>
   <e:field id="v" name="Version" type="text" readonly="true"/>
   <e:field id="d" name="Release date" type="date" required="true"/>
   <e:field id="s" name="Changes" type="text"/>
   <e:button value="Approve"/>
   <e:button value="Reject"/>
</e:form>
```
