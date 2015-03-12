Workflow variables and form fields have data types that are defined in the ``com.effektif.workflow.api.types` package, as subclasses of [`com.effektif.workflow.api.types.Type`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/Type.html):

* [com.effektif.workflow.api.types.BooleanType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/BooleanType.html)
* [com.effektif.workflow.api.types.ChoiceType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/ChoiceType.html)
* [com.effektif.workflow.api.types.DecisionType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/DecisionType.html)
* [com.effektif.workflow.api.types.EmailIdType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/EmailIdType.html)
* [com.effektif.workflow.api.types.FileIdType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/FileIdType.html)
* [com.effektif.workflow.api.types.GroupIdType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/GroupIdType.html)
* [com.effektif.workflow.api.types.JavaBeanType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/JavaBeanType.html)
* [com.effektif.workflow.api.types.ListType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/ListType.html)
* [com.effektif.workflow.api.types.NumberType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/NumberType.html)
* [com.effektif.workflow.api.types.TextType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/TextType.html)
* [com.effektif.workflow.api.types.UserIdType`](http://effektif.github.io/javadoc/com/effektif/workflow/api/types/UserIdType.html)

Each of these types defines the mapping between the Java type used internally by the engine, and the JSON value type used by the REST API and stored in MongoDB.
