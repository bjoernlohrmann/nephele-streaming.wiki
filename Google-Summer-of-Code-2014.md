This page contains a list of ideas for the [Google Summer of Code 2014](https://www.google-melange.com/gsoc/homepage/google/gsoc2014).


## For all applying GSoC Students

Thank you for your interest in the Stratosphere project. Stratosphere is a Apache 2.0 licensed distributed data processing platform. The project started in 2009 as a university research project in the Berlin area in Germany. Over the last months, we transformed Stratosphere from a university research project into an open source community effort. Have a look at our [main website](stratosphere.eu) to learn more about the project.

Since most of the team members come from the university we are very used to working together with students. This project is a very good chance for you to work with the latest research in database systems but also get in touch with an open-source community effort. Our goal of your GSoC contribution is however not focused on research by default. We are actually more interested in coding and engineering. And we have fun tasks for everyone. 
This includes web development tasks for our management console, infrastructure and build system tasks, system integration and also machine learning or distributed systems engineering.
Please get in touch with us via our [Mailing list](https://groups.google.com/forum/#!forum/stratosphere-dev) to discuss the ideas we suggest here or to discuss your own ideas for a project!


## Requirements for Students

Students applying for a GSoC project have to fulfill the following criteria to be mentored by Stratosphere.

**Application**

* Sign up at our [development mailing list](https://groups.google.com/forum/#!forum/stratosphere-dev) and introduce yourself. Where are you studing?, what programming langues do you like, which operating system are you using, what are your goals for GSoC. Tell us something about you. Also mention the project you want to do with Stratosphere. The community will discuss your proposal with you. During the discussion process, you'll also find a mentor.
* You can use our Wiki to draft your project proposal. Ask on the ML if you want a quick review.
* Submit a patch/pull request at the Stratosphere project. This ensures that you are able to work with our development process. Please ask if you have any troubles (for example with git or maven). 
* Submit your project application at [Google Summer of Code 2014](https://www.google-melange.com/gsoc/homepage/google/gsoc2014).


**Participation**
For a successful participation, we expect:
* Stable and production-ready code that is well documented and reviewed by the community.
* Active community participation: Regular pull requests, activity in GitHub (also commenting on issues from other people, reviewing pull requests)
* Proactive communication with your mentor and the community. 
* At least one blog post in our blog describing your work. We recommend that you set up your own blog to document your work.

We don't expect you to know how everything works in the beginning. Your mentor and the community will help you with all problems. However, we expect that you can take responsibility for your project and that you regularly report on the progress, get in contact if problems arise and that you comply with the requirements from Google.

## Project ideas (to discuss)

All projects require a **good understanding of Java**. We are working with git and Maven, you should have at least a basic idea what these tools do.


* Stratosphere support for executing [Cascading](http://www.cascading.org/) jobs (Robert)

Cascading is a high level abstraction for Hadoop MapReduce. The goal of this task is to create an interface for Stratosphere that is able to accept Cascading jobs. The main challenge here is to understand both Cascading and Stratosphere. We have contacts to a Cascading core-committer.
The task has a average difficulty, you should be able to understand large systems quickly.

* Stratosphere Hadoop Compatibility Layer (execute Map Reduce Jobs on Stratosphere, without changing a line of code)

Stratosphere's operators are a superset of Hadoop's operators (e.g., Stratosphere also can execute MapReduce Jobs). For this task we want to provide full compatibility with Hadoop's interfaces. 
We already implemented a wrapper for Hadoop input formats. Students must be able to understand large systems quickly. (however, not very deep. The task is mainly on the surfaces). Some skills regarding java serialization are a plus.

* Support for NodeJS (aka server side javascript) via the Language Binding. (Robert and Filip) (Other languages (Go, C++, PHP) are welcome as well)

We are currently developing a generic language binding into Stratosphere to allow more programming languages than just Java. Our reference implementation is based on Python, the data serialization is done using Google's Protocol Buffers.
The task is simple if you are very experienced with the target language (javascript, php, c, go etc.). The only thing you have to learn is google protobuf and how Stratosphere's operators work. We only accept students here that are experienced with the target language because it is very important to us that the integration feels "natural" to the user.

* Sophisticated web-based visualization of tasks in execution (as a graph, visualizing dataflow, showing statistics etc.) Look at [this](https://github.com/twitter/ambrose)

Stratosphere has already a very simple web-based monitoring tool. If there is a lot of interest among students, we can offer to split this into two tasks.
Depending on what you pick, the task can be fairly easy, since you can use existing API's within the system.
What needs to be done: a) Add a nicer, more interactive web frontend b) Gather and visualize real-time information about running jobs and the overall system health c) Provide debugging and tuning facilities. This also includes performance indicators.

* Port Stratosphere to Reef

[Reef](http://strataconf.com/stratany2013/public/schedule/detail/30895) is a new execution runtime for big data systems. The goal of this task is to port Stratosphere on top of Reef and see the performance implications. This task is very challenging and we will only accept this for a student if he/she proves to be able to successfully do this. We will ask very specific to check your understanding.

* Add Stratosphere Support for Summingbird (Aljoscha)



* Add Tachyon support to Stratosphere
* Development of a Stratosphere Standard Library with common operators.
* Automated Benchmarking Infrastructure: Data Generation, test jobs, automated execution, performance reporting.
* Support the SQL-on-Stratosphere implementation. One of our core team members is starting to implement SQL support into Stratosphere soon. A GSoC student could support the implementation.
* Implement one or multiple machine learning algorithms for Stratosphere
* Add Stratosphere to Apache BigTop.

Please also see our list of starter jobs: https://github.com/stratosphere/stratosphere/wiki/Starter-Jobs
and issues tagged as enhancements: https://github.com/stratosphere/stratosphere/issues?direction=desc&labels=enhancement&page=1&sort=updated&state=open

## Mentors
* Aljoscha Krettek
* Stephan Ewen
* Fabian Hüske
* Ufuk Celebi
* Robert Metzger

**Candidates (Backup)**: Markus Holzemer, Filip Haase, Alexander Alexandrov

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

**Mentor**: Ufuk Celebi. He is a core committer and has been working on the Stratosphere project for over a year.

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