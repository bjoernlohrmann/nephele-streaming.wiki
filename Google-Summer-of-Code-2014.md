This page contains a list of suggested task for the [Google Summer of Code 2014](https://www.google-melange.com/gsoc/homepage/google/gsoc2014) application.

The Stratosphere Team is very open to own suggestions for a GSoC project!

## Project ideas (to discuss)
* Stratosphere support for executing Cascading jobs
* Stratosphere Hadoop Compatibility Layer (execute Map Reduce Jobs on Stratosphere, without changing a line of code)
* Support for NodeJS (aka server side javascript) via the Language Binding.
* Sophisticated web-based visualization of tasks in execution (as a graph, visualizing dataflow, showing statistics etc.) Look at [this](https://github.com/twitter/ambrose)

## Project Template
(Reference http://community.kde.org/GSoC/2011/Ideas) 

**Summary**:

**Expected results**:

**Knowledge Prerequisite**:

**Mentor**:

## Port Stratosphere to Reef
**Tags:** 
**Mentor**: ?
**Description**:  


## Enhance Stratosphere's Monitoring Capabilities

**Summary**:
Stratosphere has a web-based monitoring interface that allows to review running and finished tasks.
We want to extract more information from running tasks such as memory consumption, network and disk I/O or emitted tuples. 
Ideally, these information should be visible in real-time. 
Nice to have: Integration with [Apache Ambari](http://ambari.apache.org/) using a REST Interface.

**Expected results**:
* A service within Stratosphere that collects various runtime statistics from the engine.
* A REST-based web-interface that can display the statistics in real-time

**Knowledge Prerequisite**:
Java, Distributed System Knowledge, Bootstrap, Javascript, HTML

**Mentor**: Ufuk Celebi. He works for over a year on the Stratosphere project and oversees the development of the web interface.

## Parallel & Distributed Machine Learning using Parameter Servers and Stratosphere

**Summary**:
[Parameter Servers](http://www.cs.cmu.edu/~muli/file/ps.pdf) a promising approach to parallelize certain classes of machine learning algorithms efficiently. For distributed machine learning algorithms that train a model, parameter servers are a way of storing the distributed model and to facilitate fast access and updates to that model. [Stratosphere](https://getstratosphere.org) is a system for parallel distributed data processing. Stratosphere covers a broad range of use cases and has many advanced capabilities, including efficient support for parallel iterative algorithms. This coding project would add a parameter server API to the Stratosphere system and create a uniquely efficient platform for distributed machine learning algorithms.

**Expected results**:
  - A prototypical implementation of a parameter server integrated with the Stratosphere Java API
  - An implementation of a few machine algorithms in Stratosphere against the parameter server API
  - A small experimental evaluation comparing the performance of the parameter-server based algorithms against the algorithms based on Stratosphere regular iteration API.

**Knowledge Prerequisite**:
Java, Distributed Systems, Machine Learning

**Mentor**: Stephan Ewen. He is a core committer and architect of the Stratosphere system.