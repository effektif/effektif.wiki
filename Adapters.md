## What is an adapter

*This feature is PRE-APLPHA.  The APIs can not yet be considered 
stable by any means.*  

An adapter is a server component or deamon that you write and 
host and that is connected to the workflow engine.

An adapter contains the programming logic for  
activities, datasources and/or assigners that you want to 
plug into a worfklow engine.

Adapters can be written in any language and communicate with the 
workflow engine over a REST API.

But we have a maven module called `effektif-adapter` in the codebase 
that shows how you can build an adapter an plug an activity and a data 
source into the engine.   