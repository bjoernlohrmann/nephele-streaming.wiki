This page contains tasks that we consider easy for people who want to start contributing to Stratosphere.

Please talk to us or mark somehow that you are working on a Task if you do so!
You can always ask the developers on the mailinglist or on GitHub for Help. We will to the best we can to help you. 
We really appreciate every contribution.

* Create and input format for Parquet.

* JDBC Input / Output format 
(Assigned to @emrehasan (See: https://github.com/stratosphere/stratosphere/issues/261))
This is actually a quite simple job as you don't really need to know how stratosphere works internally. You just have to implement an Interface for each Input and Output.

* Make Stratosphere part of Apache Bigtop.

* Add "Stratosphere Streaming"/Stratosphere Language Binding
(in progress)
A general purpose API to run Contracts with arbitrary binaries. So this will allow to run Stratosphere Programs written in Python, JavaScript, Go or whatever you like. We suggest using Google Protocol Buffers for that. This is the list of languages that currently support ProtoBuf: https://code.google.com/p/protobuf/wiki/ThirdPartyAddOns
First draft with python: https://github.com/rmetzger/scratch/tree/learn-protobuf
(A first implementation could also use a "string stream" interface for communication)

For Ruby: https://github.com/infochimps-labs/wukong

Issue for language binding: https://github.com/stratosphere/stratosphere/issues/377

Once the language binding framework is done, we are looking for support for more languages

* Stratosphere Connector to other systems such as MongoDB
  (Reserved) .. Please write on the ML or github if you are interested in this (even if it says "reserved"!)
*  Improve Webinterface 
 We are looking for a javascript ninja here
 self-updating job graph
* EC2 scripts
(in progress) see mailing list

* Integrate Stratosphere into https://github.com/twitter/ambrose

* Add Tachyon support to Stratosphere
Also see: https://github.com/stratosphere/stratosphere/issues/178

* Explore how Java 8 Lambdas could make the Stratosphere Java Api more fluent.
* SerDe/HCatalog support
* Stratosphere on MapReduce (similar to Giraph: Not using the MR framework, just piggy-bagging it)
* Integrate Stratosphere with Apache Ambari http://ambari.apache.org/ A Monitoring Framework
* Integrate Stratosphere with Oozie