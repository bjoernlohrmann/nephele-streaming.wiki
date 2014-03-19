List of features that have been added to the 0.5-SNAPSHOT version, or that are pending implementation and will be included in the 0.5 release.

**The release of the 0.5 version is aspired to be in the first half of April**

## Implemented Features

  - New Java API (data set centric). See [the java package](https://github.com/stratosphere/stratosphere/tree/master/stratosphere-java/src/main/java/eu/stratosphere/api/java) for details. An example to get a feeling of the API is [Word Count (tuple based)](https://github.com/stratosphere/stratosphere/blob/master/stratosphere-examples/stratosphere-java-examples/src/main/java/eu/stratosphere/example/java/wordcount/WordCount.java) or [Word Count Pojo-based](https://github.com/stratosphere/stratosphere/blob/master/stratosphere-examples/stratosphere-java-examples/src/main/java/eu/stratosphere/example/java/wordcount/WordCountCustomType.java)
  - Better YARN support
  - Avro Support
  - Broadcast Variables
  - Dynamic termination criterion in iterations
  - Collection data sources
  - JDBC data sources and sinks
  - Hadoop input format and output format support
  - Simplifications in the CLI client
  - Java 8 compatibility
  - Streaming Deadlock detection and resolution in the data flow compiler
  - Many stability fixes 
  - Configurable output write modes (overwrite vs. no_overwrite)


## Pending Features
  - Fully fledged type support for the new API
  - Support for variable length data types in the delta iteration solution sets.
  - Semantic Assertions/Properties on UDFs for the new Java API
  - Documentation of CLI client updates


## Feature scheduled for release 0.6
  - Add TupleDataSets for logical field addressing
  - Add expression language support for the Java API
