# System Architecture

The current prototype of the Stratosphere system is a stack of the [Nephele](Nephele) execution engine, the [PACT](PACT)  programming model and compiler, the [Sopremo operator model](wiki/SopremoOM), and the [meteor query language](wiki/MeteorQuery). 

{{ :wiki:stack.png?500 |}}


*  [Nephele - Overview](Nephele)


*  Nephele Components
    * [JobManager](JobManager)
    * [TaskManager](TaskManager)
    * [InstanceManager](InstanceManager)
    * [Scheduler](Scheduler)
    * [MemoryManager](MemoryManager)
    * [IOManager](IOManager)
    * [NepheleGUI](NepheleGUI)
    * [Client](Nephele)


*  [PACT - Overview](PACT)


*  PACT Components
    * [PACT Programming Model](PactPM)
    * [PACT Compiler](PactCompiler)
    * [Internal PACT Strategies](PactStrategies)
    * [PACT Memory Management](PactMemoryManagement)
    * [PACT Clients](ExecutePactProgram)


*  [Sopremo - Overview](wiki/SopremoOM)


*  [Meteor - Overview](wiki/MeteorQuery)

