This page contains tasks that we consider easy for people who want to start contributing to Stratosphere.

Please talk to us or mark somehow that you are working on a Task if you do so!
You can always ask the developers on the mailinglist or on GitHub for Help. We will to the best we can to help you. 
We really appreciate every contribution.

* Create parallel collections for stratosphere. The goal is that you can simply make a Java or Scala List of elements the input to a Stratosphere program. Initially, we can assume small lists that can be sent as part of the program parameters.
* Create and input format for Parquet.
* JDBC Input / Output format for Stratosphere (Assigned to @emrehasan (See: https://github.com/stratosphere/stratosphere/issues/261))
This is actually a quite simple job as you don't really need to know how stratosphere works internally. You just have to implement an Interface for each Input and Output.
* Make Stratosphere part of Apache Bigtop.
* (Reserved) Add "Stratosphere Streaming"/Stratosphere Language Binding. A general purpose API to run Contracts with arbitrary binaries. So this will allow to run Stratosphere Programs written in Python, JavaScript, Go or whatever you like. We suggest using Google Protocol Buffers for that. This is the list of languages that currently support ProtoBuf: https://code.google.com/p/protobuf/wiki/ThirdPartyAddOns
First draft with python: https://github.com/rmetzger/scratch/tree/learn-protobuf
(A first implementation could also use a "string stream" interface for communication)
For Ruby: https://github.com/infochimps-labs/wukong
* (Reserved) Stratosphere Connector to other systems such as MongoDB
* Improve Webinterface (self-updating job graph)
* (Taken) EC2 scripts
* Explore how Java 8 Lambdas could make the Stratosphere Java Api more fluent.
* Add Tachyon support to Stratosphere. Also see: https://github.com/stratosphere/stratosphere/issues/178
* SerDe/HCatalog support
* Stratosphere on MapReduce (similar to Giraph: Not using the MR framework, just piggy-bagging it)
* Integrate Stratosphere with Apache Ambari http://ambari.apache.org/ A Monitoring Framework
* Integrate Stratosphere with Oozie