Workflow variables and form fields have data types that are defined in the `com.effektif.workflow.api.types` package, as subclasses of [`com.effektif.workflow.api.types.Type`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/Type.html):

* [`BooleanType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/BooleanType.html)
* [`ChoiceType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/ChoiceType.html)
* [`DecisionType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/DecisionType.html)
* [`EmailIdType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/EmailIdType.html)
* [`FileIdType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/FileIdType.html)
* [`GroupIdType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/GroupIdType.html)
* [`JavaBeanType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/JavaBeanType.html)
* [`ListType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/ListType.html)
* [`NumberType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/NumberType.html)
* [`TextType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/TextType.html)
* [`UserIdType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/UserIdType.html)

Each of these types defines the mapping between the Java type used internally by the engine, and the JSON value type used by the REST API and stored in MongoDB.
