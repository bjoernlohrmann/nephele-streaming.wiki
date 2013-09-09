# System Architecture

The current prototype of the Stratosphere system is a stack of the [Nephele](wiki/nephele) execution engine, the [PACT](wiki/pact)  programming model and compiler, the [Sopremo operator model](wiki/sopremoom), and the [meteor query language](wiki/meteorquery). 

{{ :wiki:stack.png?500 |}}


*  [Nephele - Overview](wiki/nephele)


*  Nephele Components
    * [JobManager](wiki/jobmanager)
    * [TaskManager](wiki/taskmanager)
    * [InstanceManager](wiki/instancemanager)
    * [Scheduler](wiki/scheduler)
    * [MemoryManager](wiki/memorymanager)
    * [IOManager](wiki/iomanager)
    * [NepheleGUI](wiki/nephelegui)
    * [Client](wiki/nephele)


*  [PACT - Overview](wiki/pact)


*  PACT Components
    * [PACT Programming Model](wiki/pactpm)
    * [PACT Compiler](wiki/pactcompiler)
    * [Internal PACT Strategies](wiki/pactstrategies)
    * [PACT Memory Management](wiki/pactmemorymanagement)
    * [PACT Clients](wiki/executepactprogram)


*  [Sopremo - Overview](wiki/sopremoom)


*  [Meteor - Overview](wiki/meteorquery)

