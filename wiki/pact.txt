====== PACT Architecture ======

PACT is a parallel [[PactPM|programming model]] and extends MapReduce. PACT provides a user API to write parallel data processing tasks. Programs written in the PACT programming model are translated by the [[PactCompiler| PACT Compiler]] into a Nephele job and and executed on [[Nephele|Nephele]]. In fact, Nephele considers PACT programs as regular Nephele jobs; to Nephele, PACT programs are arbitrary user programs. 

----

For details on the architectural components, refer to the following sections:
  * [[PactPM|PACT Programming Model]]
  * [[PactCompiler|PACT Compiler]]
  * [[PactStrategies|Internal PACT Strategies]]
  * [[ExecutePactProgram|PACT Clients]]