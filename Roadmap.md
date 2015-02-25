# Phase 1

* March 16
* Availability of the source code
* Initial documentation
* First alpha release

Included:
- [x] simple api 
  - [x] easy to use fluent api
  - [x] easy programmable creation and deployment of process models
  - [x] jackson json support for process engine interface
- [x] process parsing with error & warning reporting
  - [x] error location support (java & file) 
- [x] pluggable persistence architecture 
  - [x] mongodb persistence
  - [x] in-memory persistence
- [x] process execution
  - [x] easy to understand activity instance model
  - [x] support for BPMN default semantics
  - [x] synchonous and asynchronoux execution of activities
  - [x] activity worker pattern / adapters
- [x] easy plugin architecture
  - [x] programmable registration of pluggable types
  - [x] service loading of pluggable types
  - [x] activity types
     - [x] user defined activity types
     - [x] engine level user defined activity types
     - [x] inline defined and configured activity types
  - [x] data types
     - [x] user defined data types
     - [x] process level configured data types
     - [x] engine level configured data types
     - [x] inline defined and configured data types
     - [x] default types like text, ... 
  - [x] data sources
     - [x] user defined object types (without beans) 
- [x] activity in / output parameters
  - [x] static value 
  - [x] variable & expression binding 

# Phase 2

* July 1st
* Free online workflow builder tool
* DataSource & activity adapters
* First beta release
* Enhanced documentation

# Phase 3

* October 1st
* GA release
