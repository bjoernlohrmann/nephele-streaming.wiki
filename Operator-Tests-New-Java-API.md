The operator tests are split in two parts:

- UnitTests (UT) to check correct parameters and early failing (basically everything is not checked by Java's Type Safety). These tests are located in the ```stratosphere-java``` module
- ITCases (IT) for result correctness. These tests are located in the ```stratosphere-tests``` module.

**[Filter](https://github.com/stratosphere/stratosphere/blob/a7d10395058f21f1c66375857c92544ef2a78ce9/stratosphere-tests/src/test/java/eu/stratosphere/test/javaApiOperators/FilterITCase.java) (DONE)**
 - IT: check correctness of all-rejecting filter
 - IT: check correctness of all-passing filter
 - IT: check correctness of filters on tuples
 - IT: check correctness of filter on basic type
 - IT: check correctness of filter on custom data type
 - **IT: check correctness of filter with broadcast set (MISSING)**

**Map**
 - IT: check correctness of identity mapper
 - IT: check correctness of type conversion mapper (e.g., Custom to Tuple)
 - IT: check correctness of mapper on tuple
 - IT: check correctness of mapper on custom data type
 - IT: check correctness of mapper if UDF returns input object (mutable object bugs)
 - IT: check correctness of mapper with broadcast set

**FlatMap**
 - IT: check correctness of non-passing flatmapper
 - IT: check correctness of data duplicating flatmapper
 - IT: check correctness of flatmapper with varying number of emitted tuples
 - IT: check correctness of type conversion flatmapper (e.g., Custom to Tuple)
 - IT: check correctness of mapper if UDF returns input object multiple times and changes it in between (mutable object bugs)
 - IT: check correctness of flatmapper with broadcast set

**Reduce**
 - UT: check that key field selectors are only possible on tuples
 - UT: check that group sorting can (currently) only be done on tuples with key field selectors
 - UT: check that group sorting can only be done for reduce and group reduce
 - IT: check correctness of reduce on tuples with key field selector
 - IT: check correctness of reduce on tuples with key field selector and group sorting
 - IT: check correctness of reduce on tuples with key extractor
 - IT: check correctness of reduce on custom type with key extractor
 - IT: check correctness of reduce if UDF returns (first) input object (mutable object bug)
 - IT: check correctness of reduce with broadcast set
 - IT: check correctness of reduce with groups of size 1 and 2 (can be combined with one of the other ITcases)
 - IT: check correctness of all-reduce for tuple
 - IT: check correctness of all-reduce for custom types
 
**GroupReduce**
 - (UT: check that key field selectors are only possible on tuples) (covered by same test as Reduce)
 - (UT: check that group sorting can (currently) only be done on tuples with key via field selectors) (covered by same test as Reduce)
 - (UT: check that group sorting can only be done for reduce and group reduce) (covered by same test as Reduce)
 - IT: check correctness of groupReduce on tuples with key field selector
 - IT: check correctness of groupReduce on tuples with key field selector and group sorting
 - IT: check correctness of groupReduce on tuples with key extractor
 - IT: check correctness of groupReduce on custom type with type extractor
 - IT: check correctness of groupReduce if UDF returns input objects multiple times and changes it in between (mutable object bugs)
 - IT: check correctness of groupReduce with broadcast set
 - IT: check correctness of all-groupreduce for tuples with key field selector
 - IT: check correctness of all-groupreduce for custom types with key extractor

**Join**
 - UT: check that key field selectors are only possible on tuple inputs
 - UT: check early failure of unsupported join methods (leftsemi, rightsemi, leftanti, rightanti), (not in API leftouter, rightouter, yet)
 - IT: check correctness of join on two tuple input with key field selectors
 - IT: check correctness of join on two custom type inputs with key extractors
 - IT: check correctness of join a tuple input with key field selector and a custom type input with key extractor
 - IT: check correctness of joinWithHuge (only correctness of result, plan check should be done somewhere else)
 - IT: check correctness of joinWithTiny (only correctness of result, plan check should be done somewhere else)
 - IT: check correctness of join if UDF returns left input object
 - IT: check correctness of join if UDF returns right input object
 - IT: check correctness of join with broadcast set

**Cross**
 - IT: check correctness of cross on two tuple inputs 
 - IT: check correctness of cross on two custom type inputs
 - IT: check correctness of cross a tuple input and a custom type input
 - IT: check correctness of crossWithHuge (only correctness of result, plan check should be done somewhere else)
 - IT: check correctness of crossWithTiny (only correctness of result, plan check should be done somewhere else)
 - IT: check correctness of cross if UDF returns left input object
 - IT: check correctness of cross if UDF returns right input object
 - IT: check correctness of cross with broadcast set

**CoGroup**
 - UT: check that key field selectors are only possible on tuple inputs
 - IT: check correctness of cogroup on two tuple input with key field selectors
 - IT: check correctness of cogroup on two custom type inputs with key extractors
 - IT: check correctness of cogroup a tuple input with key field selector and a custom type input with key extractor
 - IT: check correctness of cogroup if UDF returns left input objects
 - IT: check correctness of cogroup if UDF returns right input objects
 - IT: check correctness of cogroup with broadcast set

**InputFormats**
 - UT: CSV format: check that field selections are correct (field masks, flags)
 - UT: CSV format: check that types and fields match
 - IT: check correctness of CSV input format for different masks and delimiters.
 - IT: check correctness of Text input format for different delimiters.

**OutputFormats**
 - UT: CSV format only accepts tuple inputs

**Projection (DONE, BUT NOT MERGED)**
 - UT: check only tuple dataset
 - UT: check valid field selection
 - UT: check valid field types
 - IT: check correctness of projection with field indexes
 - IT: check correctness of projection with field mask
 - IT: check correctness of projection with field flags

**Union (OPERATOR NOT IMPLEMENTED)**
 - IT: check correctness of union on tuple input
 - IT: check correctness of union on custom object

**Distinct (OPERATOR NOT IMPLEMENTED)**
 - IT: check correctness of distinct on tuple input with key field selector
 - IT: check correctness of distinct on tuple input with key extractor
 - IT: check correctness of distinct on custom type with key extractor

**Operators for which no tests have been defined yet**
 - Aggregation
 - AllAggregate
 - Iterate