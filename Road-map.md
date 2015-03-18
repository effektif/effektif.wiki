# Phase 1

* 3.0.0-alpha1 release on 16 March 2015
* Source code availability
* Initial documentation in the GitHub wiki

Included:
- [x] simple API 
  - [x] easy-to-use fluent API
  - [x] programmable creation and deployment of process models
  - [x] Jackson JSON support for the process engine interface
- [x] process parsing with error & warning reporting
  - [x] error location support (Java & file) 
- [x] pluggable persistence architecture 
  - [x] MongoDB persistence
  - [x] in-memory persistence
- [x] process execution
  - [x] easy-to-understand activity instance model
  - [x] support for BPMN default semantics
  - [x] synchronous and asynchronous activity execution
  - [x] activity worker pattern / adapters
- [x] plug-in architecture
  - [x] programmable registration of pluggable types
  - [x] service loading of pluggable types
  - [x] activity types
     - [x] user-defined activity types
     - [x] engine-level user-defined activity types
     - [x] inline defined and configured activity types
  - [x] data types
     - [x] user defined data types
     - [x] process level configured data types
     - [x] engine level configured data types
     - [x] inline defined and configured data types
     - [x] default types, such as text, number, list, etc…
     - [x] expressions with automatic, lazy reference loading
  - [x] data sources
     - [x] user-defined object types (without beans) 
- [x] activity input/output parameters
  - [x] static value
  - [x] variable & expression binding 

# Phase 2

* First beta release
* Target Q2 2015
* Focus: Collect community feedback
* Free online workflow builder tool
* DataSource & activity adapters

# Phase 3

* First GA release
* Target Q3 2015
* Focus: Stability and finalizing APIs
* Backwards compatibility of persistence and APIs

# Phase 4

* Add node.js support