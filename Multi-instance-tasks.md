Sometimes, a workflow defines work for a collection, such as a software release process that requires a deployment step for each server in a cluster. In the workflow model, you might model this with a `servers` variable that contains a list of server names. When you execute the workflow, you need to create a `Deploy release` task for each server in the list.

In Effektif, several [[activity types]] support this case with _multi-instance_ model semantics:

* [[Adapter Activity]]
* [[Call Activity]]
* [[Email Task]]
* [[User Task]]
