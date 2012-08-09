====== TPCH - Query 3 ======

The source code of this example can be found [[https://github.com/stratosphere-eu/stratosphere/blob/master/pact/pact-examples/src/main/java/eu/stratosphere/pact/example/relational/TPCHQuery3.java|here]].
===== Task Description =====
The TPC-H benchmark is a decision support benchmark on relational data (see http:%%//%%www.tpc.org/tpch/). The example below shows a PACT program realizing a modified version of Query 3 from TPC-H including one join, some filtering and an aggregation. The original query contains another join with the //Customer// relation, which we omitted to reduce the size of the example.
The picture below shows the schema of the data to be analyzed and the corresponding SQL query.

{{tpch3_taskDescription.2.png}}

===== PACT Program =====
The example PACT program implements the SQL Query given above in the Java class [[https://github.com/stratosphere-eu/stratosphere/blob/master/pact/pact-examples/src/main/java/eu/stratosphere/pact/example/relational/TPCHQuery3.java|eu.stratosphere.pact.example.relational.TPCHQuery3]] in the pact-examples module. 

{{tpch3_pactProgram.2.png}}

  - The program starts with two data sources, one for the //Orders// relation and one for the //Lineitem// relation. The input format for both data sources uses the first attribute as key. For orders the first attribute is the primary key of the relation. Therefore, the key of each key/value-pair is unique and a //!UniqueKey// Output Contract is attached to the orders data source.
  - Each data source is followed by a Map contract:
   - Orders: Filtering and projection is done for the orders table in the map step. Since the key is not changed, a //!SameKey// Output Contract is attached.
   - LineItem: Columns that are not needed are projected out in the map step. Since this map step does not alter the key,a //!SameKey// Output Contract is attached.
  - The join is realized in a //Match// contract. The join condition (i.e., equality of orderkey attributes) is ensured by //Match//. Hence, the user code only concatenates the attributes of both tuples and builds a new key by concatenating orderkey and shippriority. The new key is a super key of the input key. Therefore, a //!SuperKey// Output Contract is attached.
  - The //Reduce// step realizes the grouping by orderkey and shippriority and calculates the sum on the extended price. Partial sums are calculated in the combine step.
  - The result is written back to a data sink.
===== Program Arguments =====

For this example job, four arguments must be provided to the ''getPlan()'' method. Namely:
  - ''int noSubStasks'': Degree of parallelism for all tasks.
  - ''String orders'': Path to the //Orders// relation.
  - ''String lineitem'': Path to the //Lineitem// relation.
  - ''String outputPath'': Destination path for the result output.

See //!ExecutePactProgram// or details on how to specify paths for Nephele.

===== Data Generation =====
The TPC-H benchmark suite provides a data generator tool (DBGEN) for generating sample input data (see http://www.tpc.org/tpch/). To use it together with PACT, take the following steps: 

  - Download and unpack DBGEN
  - Make a copy of //makefile.suite// called //Makefile// and perform the following changes:
 <code>
#PACT program was tested with DB2 data format
DATABASE = DB2
MACHINE  = LINUX
WORKLOAD = TPCH

#according to your compiler, mostly gcc
CC       = gcc
 </code>

  - Build DBGEN using //make//
  - Generate lineitem and orders relations using dbgen. A scale factor (-s) of 1 results in a generated data set with about 1 GB size. 
 <code>
./dbgen -T o -s 1
 </code>

