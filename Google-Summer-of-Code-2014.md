This page contains a list of suggested task for the [Google Summer of Code 2014](https://www.google-melange.com/gsoc/homepage/google/gsoc2014) application.

The Stratosphere Team is very open to own suggestions for a GSoC project!

## Project ideas (to discuss)
* Stratosphere support for executing Cascading jobs (Robert)
* Stratosphere Hadoop Compatibility Layer (execute Map Reduce Jobs on Stratosphere, without changing a line of code)
* Support for NodeJS (aka server side javascript) via the Language Binding. (Robert and Filip)
* Sophisticated web-based visualization of tasks in execution (as a graph, visualizing dataflow, showing statistics etc.) Look at [this](https://github.com/twitter/ambrose)
* Port Stratosphere to Reef
* Add Stratosphere Support for Summingbird (Aljoscha)

Please also see our standard list of starter jobs: https://github.com/stratosphere/stratosphere/wiki/Starter-Jobs
and issues tagged as enhancements: https://github.com/stratosphere/stratosphere/issues?direction=desc&labels=enhancement&page=1&sort=updated&state=open
## Project Template
(Reference http://community.kde.org/GSoC/2011/Ideas) 

**Summary**:

**Expected results**:

**Knowledge Prerequisite**:

**Mentor**:




## Enhance Stratosphere's Monitoring Capabilities

**Summary**:
Stratosphere has a web-based monitoring interface that allows to review running and finished tasks.
We want to extract more information from running tasks such as memory consumption, network and disk I/O or emitted tuples. 
Ideally, these information should be visible in real-time. 
Nice to have: Integration with [Apache Ambari](http://ambari.apache.org/) using a REST Interface.
See also this [issue](https://github.com/stratosphere/stratosphere/issues/456)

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

## Spatial Data Processing Library for Stratosphere

**Summary**:
Processing of spatial data is a compute intensive task it often requires fuzzy and approximate techniques. For example, joining GPS traces with spatial map data such as OpenStreetMap to identify routes needs to tolerate imprecise GPS signals. If done on a large scale, spatial processing tasks can benefit from massively parallel processing platforms such as MapReduce or Stratosphere.
We propose a project to draft and bootstrap a geo-spatial processing library for the parallel Stratosphere analytics system.

**Expected results**:
* A library to process spatial data in a massively parallel fashion with Stratosphere. 
* The library could include a variety of processing algorithms such as a fuzzy spatial join for different applications (containment in area, minimum distance to object, intersection of polygons), and spatial partitioning and indexing techniques.

**Knowledge Prerequisite**:
Java or Scala, distributed algorithm design or spatial data processing

**Mentor**: Fabian Hueske. He is a core committer and architect of the Stratosphere system.