Workflows can be created in three different ways:

1. **Programatically** - included in this open source project, see elsewhere in this documentation.
2. **Importing BPMN** - included in this open source project, see elsewhere in this documentation.
3. **The Effektif online workflow builder** - (Coming soon) This requires a free online Effektif developer account.

To use the Effektif online workflow builder, register a free developer account here (TODO).

## Basic workflow execution

A workflow is composed of mostly activities (aka nodes, boxes) and transitions (aka edges, arrows).
Use transitions to specify sequence flow.  This means that the destination activity is started 
when the source activity is completed.

All activities without incoming transitions will be started then the workflow starts.

The workflow ends when all activities with no outgoing transition are complete.

See also: [[Activity types]].