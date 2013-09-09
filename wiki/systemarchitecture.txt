====== System Architecture ======

The current prototype of the Stratosphere system is a stack of the [[Nephele|Nephele]] execution engine, the [[PACT|PACT]]  programming model and compiler, the [[wiki:SopremoOM|Sopremo operator model]], and the [[wiki:MeteorQuery|meteor query language]]. 

{{ :wiki:stack.png?500 |}}

  * [[Nephele|Nephele - Overview]]

  * Nephele Components
    * [[JobManager|JobManager]]
    * [[TaskManager|TaskManager]]
    * [[InstanceManager|InstanceManager]]
    * [[Scheduler|Scheduler]]
    * [[MemoryManager|MemoryManager]]
    * [[IOManager|IOManager]]
    * [[NepheleGUI]]
    * [[Nephele|Client]]

  * [[PACT|PACT - Overview]]

  * PACT Components
    * [[PactPM|PACT Programming Model]]
    * [[PactCompiler|PACT Compiler]]
    * [[PactStrategies|Internal PACT Strategies]]
    * [[PactMemoryManagement|PACT Memory Management]]
    * [[ExecutePactProgram|PACT Clients]]

  * [[wiki:SopremoOM|Sopremo - Overview]]

  * [[wiki:MeteorQuery|Meteor - Overview]]
