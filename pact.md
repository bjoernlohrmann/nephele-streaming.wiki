# PACT Architecture

PACT is a parallel [programming model](wiki/pactpm) and extends MapReduce. PACT provides a user API to write parallel data processing tasks. Programs written in the PACT programming model are translated by the [ PACT Compiler](wiki/pactcompiler) into a Nephele job and and executed on [Nephele](wiki/nephele). In fact, Nephele considers PACT programs as regular Nephele jobs; to Nephele, PACT programs are arbitrary user programs. 

----

For details on the architectural components, refer to the following sections:

*  [PACT Programming Model](wiki/pactpm)

*  [PACT Compiler](wiki/pactcompiler)

*  [Internal PACT Strategies](wiki/pactstrategies)

*  [PACT Clients](wiki/executepactprogram)
