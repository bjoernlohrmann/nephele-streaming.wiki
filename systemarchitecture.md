# System Architecture

The current prototype of the Stratosphere system is a stack of the [Nephele](nephele) execution engine, the [PACT](pact)  programming model and compiler, the [Sopremo operator model](sopremoom), and the [meteor query language](meteorquery). 

{{ :wiki:stack.png?500 |}}


*  [Nephele - Overview](nephele)


*  Nephele Components
    * [JobManager](jobmanager)
    * [TaskManager](taskmanager)
    * [InstanceManager](instancemanager)
    * [Scheduler](scheduler)
    * [MemoryManager](memorymanager)
    * [IOManager](iomanager)
    * [NepheleGUI](nephelegui)
    * [Client](nephele)


*  [PACT - Overview](pact)


*  PACT Components
    * [PACT Programming Model](pactpm)
    * [PACT Compiler](pactcompiler)
    * [Internal PACT Strategies](pactstrategies)
    * [PACT Memory Management](pactmemorymanagement)
    * [PACT Clients](executepactprogram)


*  [Sopremo - Overview](sopremoom)


*  [Meteor - Overview](meteorquery)

