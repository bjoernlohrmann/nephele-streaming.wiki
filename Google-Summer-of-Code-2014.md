This page contains a list of ideas for the [Google Summer of Code 2014](https://www.google-melange.com/gsoc/homepage/google/gsoc2014).


## For all applying GSoC Students

Thank you for your interest in the Stratosphere project. Stratosphere is a Apache 2.0 licensed distributed data processing platform. The project started in 2009 as a university research project in the Berlin area in Germany. Over the last months, we transformed Stratosphere from a university research project into an open source community effort. Have a look at our [main website](http://stratosphere.eu) to learn more about the project. The [documentation](http://stratosphere.eu/docs/latest) and [examples](https://github.com/stratosphere/stratosphere/tree/master/stratosphere-examples) provide a good starting point to get to know the system. You can also have a look at [BigDataClass.org](http://bigdataclass.org), which provides programming exercises based on Stratosphere. We don't expect you to fully understand our system in the beginning. Many projects do not require a full understanding of the system internals.

Since many of the team members have been student or research assistants at universities, we are used to work together with students. This project is a very good chance for you to learn about cutting-edge research in analytical data processing but also to get in touch with an open-source community effort. Even though Stratosphere originates from a research project, this does not mean that your GSoC contribution should be primarily targeted towards a research. We are actually very interested in solid coding and engineering and offer a wide variety of fun tasks. 
This includes web development tasks for our management console, infrastructure and build system tasks, system integration, and also machine learning or distributed systems engineering.
Please get in touch with us via our [Mailing list](https://groups.google.com/forum/#!forum/stratosphere-dev) to discuss the ideas we suggest here or propose your own ideas for a project!

**Note**: the project ideas presented on this page are only propsals. Feel free to come up with your own ideas or adapt our porposals.

## Requirements for Students

Students applying for a GSoC project have to fulfill the following criteria to be mentored by Stratosphere.

**Application**

* Sign up to our [development mailing list](https://groups.google.com/forum/#!forum/stratosphere-dev) and introduce yourself. Tell us something about you and present your idea of a GSoC project. We will discuss your proposal with you. During the discussion process, you'll also find a mentor.
* You can use our Wiki to draft your project proposal. Ask on the ML if you want a quick review.
* Submit a patch/pull request at the Stratosphere project. This ensures that you are able to work with our development process. Please let us know if you have any troubles (for example with git or maven). 
* Submit your project application/proposal at [Google Summer of Code 2014](https://www.google-melange.com/gsoc/homepage/google/gsoc2014). Please remember to include your GitHub username so that we can associate your application with your contribution.


**Participation**

For a successful participation, we expect:
* Stable and production-ready code that is well documented and reviewed by the community.
* Active community participation: Regular pull requests, activity in GitHub (also commenting on issues from other people, reviewing pull requests)
* Proactive communication with your mentor and the community. 
* At least one blog post in our blog describing your work. We recommend that you set up your own blog to document your work.

We don't expect you to know how everything works in the beginning. Your mentor and the community will help you with all problems. However, we expect that you can take responsibility for your project and that you regularly report on the progress, get in contact if problems arise, and that you comply with Google's requirements.

## Project ideas

All projects require a **good understanding of Java**. We are working with git and Maven, you should have at least a basic idea what these tools do.

### Idea template

... Some Text ...

Property | Rating 
--- | --- 
Overall difficulty | From + to ++++
Non-coding/engineering | 0%-100%
Language/technology | Java, ..
Suggested Mentor | A name

Non-coding/engineering means tasks like: researching on other systems, automation (scripting, configuring), documenting, unusual high communication requirements.


### Stratosphere Hadoop Compatibility Layer (execute Map Reduce Jobs on Stratosphere, without changing a line of code)

Stratosphere's operators are a superset of Hadoop's operators (e.g., Stratosphere also can execute MapReduce Jobs). For this task we want to provide full compatibility with Hadoop's interfaces. 
We already implemented a wrapper for Hadoop input formats. Students must be able to understand large systems quickly. (however, not very deep. The task is mainly on the surfaces). Some skills regarding java serialization are a plus.

Property | Rating 
--- | --- 
Overall difficulty | ++
Non-coding/engineering | 30%
Language/technology | Java, Hadoop
Suggested Mentor | Robert

### Enhance Stratosphere's Monitoring Capabilities

Stratosphere has a web-based monitoring interface that allows to review running and finished tasks.
We want to extract more information from running tasks such as memory consumption, network and disk I/O or emitted tuples. 
Ideally, these information should be visible in real-time. 
Nice to have: Integration with [Apache Ambari](http://ambari.apache.org/) using a REST Interface.
See also this [issue](https://github.com/stratosphere/stratosphere/issues/456)

**Expected results**:
* A service within Stratosphere that collects various runtime statistics from the engine.
* A REST-based web-interface that can display the statistics in real-time


Property | Rating 
--- | --- 
Overall difficulty | +
Non-coding/engineering | 40%
Language/technology | Java, Distributed System Knowledge, Bootstrap, Javascript, HTML
Possible Mentor | Ufuk 

### Web-based visualization of tasks in execution (as a graph, visualizing dataflow, showing statistics etc.) 

Stratosphere has already a very simple web-based monitoring tool. If there is a lot of interest among students, we can offer to split this into two tasks.
Depending on what you pick, the task can be fairly easy, since you can use existing API's within the system.
What needs to be done: a) Add a nicer, more interactive web frontend b) Gather and visualize real-time information about running jobs and the overall system health c) Provide debugging and tuning facilities. This also includes performance indicators.
Also have a look at [ambrose](https://github.com/twitter/ambrose).

Property | Rating 
--- | --- 
Overall difficulty | +
Non-coding/engineering | 40%
Language/technology | Java, Jetty, JavaScript, JSON, HTML, Bootstrap
Suggested Mentor | Ufuk





### Support the SQL-on-Stratosphere implementation. 

This task is difficult (Java and SQL skills required) and requires outstanding communication skills.

One of our core team members is starting to implement SQL support into Stratosphere. A GSoC student can support the implementation. Our current plan is to use [optiq](https://github.com/julianhyde/optiq) for the SQL implementation. Since we start from ground off, there are a lot of important architecture decisions to be made, so this task involves a lot of communication with other community members.

Property | Rating 
--- | --- 
Overall difficulty | ++
Non-coding/engineering | 50%
Language/technology | Java, SQL
Possible Mentor | Fabian 

### Automated Benchmarking Infrastructure: Data Generation, test jobs, automated execution, performance reporting.

This task requires knowledge of Bash-scripting, Linux and Cloud infrastructures such as OpenStack.

Stratosphere has automated unit-tests but no end-to-end tests that run nightly on a cluster. We already have started developing a [testjob](https://github.com/stratosphere/testjob) that uses most of our operators. The test job needs some more tests and an end-to-end automated integration so that we can run it automatically.
Additionally, we would like to have an infrastructure that measures the execution performance of this and other test jobs to see if new features improve the performance of the system.

Property | Rating 
--- | --- 
Overall difficulty | ++
Non-coding/engineering | 50%
Language/technology | Java, Scripting, Infrastructure
Possible Mentor | Alexander 

### Implement one or multiple machine learning algorithms for Stratosphere

**Requires machine learning skills**
Since Stratosphere's runtime is perfectly suited for machine learning and graph processing algorithms, we want to provide a set of standard ML algorithms. 
Implementing machine learning algorithms for distributed systems is a very challenging task. Some problems are difficult to scale, strong mathematical and statistics skills are required here.
A possible project suggestion could use a research paper as a reference for an implementation. Ask on our mailing list for that.

Property | Rating 
--- | --- 
Overall difficulty | +++
Non-coding/engineering | 40%
Language/technology | Java
Possible Mentor | Alexander 

### New Example Jobs / Development of a Stratosphere Standard Library with common operators.

At the current state, Stratosphere's examples are a bit academic and we would like to have more realistic ones. A student could suggest to implement a set of new examples that are more relevant to industry users. After that, the student probably knows what's lacking the most in Stratosphere to conduct common analysis task. Therefore, the student should develop a Standard Library for Stratosphere that contains code for some standard operations such as building a histogram, sampling over data or doing some standard aggregations (min, max, avg). 

Property | Rating 
--- | --- 
Overall difficulty | +
Non-coding/engineering | 40%
Language/technology | Java, (optional Scala)
Possible Mentor | Ufuk 

### Spatial Data Processing Library for Stratosphere

**Summary**:
Processing of spatial data is a compute intensive task as it often requires fuzzy and approximate techniques. For example, joining GPS traces with spatial map data such as OpenStreetMap to identify routes needs to tolerate imprecise GPS signals. If done on a large scale, spatial processing tasks can benefit from massively parallel processing platforms such as MapReduce or Stratosphere.
We propose a project to draft and bootstrap a geo-spatial processing library for the parallel Stratosphere analytics system.

**Expected results**:
* A library to process spatial data in a massively parallel fashion with Stratosphere. 
* The library could include a variety of processing algorithms such as a fuzzy spatial join for different applications (containment in area, minimum distance to object, intersection of polygons), and spatial partitioning and indexing techniques.

Property | Rating 
--- | --- 
Overall difficulty | +
Non-coding/engineering | 40%
Language/technology | Java or Scala, distributed algorithm design or spatial data processing
Possible Mentor | Fabian Hueske 

### Stratosphere support for executing [Cascading](http://www.cascading.org/) jobs

Cascading is a high level abstraction for Hadoop MapReduce. The goal of this task is to create an interface for Stratosphere that is able to accept Cascading jobs. The main challenge here is to understand both Cascading and Stratosphere. We have contacts to a Cascading core-committer.
The task has a average difficulty, you should be able to understand large systems quickly.

Property | Rating 
--- | --- 
Overall difficulty | +
Non-coding/engineering | 20%
Language/technology | Java, Gradle, Maven, Hadoop
Suggested Mentor | Robert, Stephan

### Add Stratosphere to Apache BigTop.

Requires very good understanding of build systems (maven, apt, rpm) and bash scripting.

Apache Bigtop is an open source distribution for big data systems (probably similar what debian is to linux). The goal of this task is to interact with both the BigTop and the Stratosphere community to fulfill all requirements BigTop has to accept new projects.
This includes Stratosphere packages for debian and red-hat linux, integration into their integration tests and automated builds for their virtual machines.

Property | Rating 
--- | --- 
Overall difficulty | ++
Non-coding/engineering | 40%
Language/technology | Java, (Bash-)Scripting, Maven (important!), Linux skills
Possible Mentor | Robert 

### Stratosphere on Hadoop MapReduce v1 (similar to SIMR)

There are many options to run Stratosphere in a cluster. The recommended approach is using YARN, which is available since Hadoop 2.2.0.
Another approach is installing Stratosphere on the cluster, similar to MapReduce. If users are not willing to do this, there is currently not way to execute Stratosphere on a cluster running Hadoop v1. Spark recently introduced an approach called [SIMR](http://databricks.github.io/simr/). It piggybags the mappers of the MapReduce framework to distribute Spark in the cluster. Other systems such as [Giraph](https://giraph.apache.org/) have followed this approach before.

The student project would be implementing a "fake MapReduce" job that launches Stratosphere in a cluster.
Problems to solve: distribution of the files required for Stratosphere in the cluster. Proper integration with the MR framework (progress reporting), testing (there might be interferences with HDFS for example) and documentation.

Property | Rating 
--- | --- 
Overall difficulty | +
Non-coding/engineering | 20%
Language/technology | Java, Hadoop, some Scala
Possible Mentor | Robert 

### Support for other languages via the language binding.

We are currently developing a generic language binding into Stratosphere to allow more programming languages than just Java. Our reference implementation is based on Python, the data serialization is done using Google's Protocol Buffers.
The task is simple if you are very experienced with the target language (**javascript, ruby, php, c++, go, or others**). The only thing you have to learn is Google protobuf and how Stratosphere's operators work. We only accept students here that are experienced with the target language because it is very important to us that the integration feels "natural" to the user.

Property | Rating 
--- | --- 
Overall difficulty | +
Non-coding/engineering | 10%
Language/technology | Java, target language, Data Serialization, Protobufs
Suggested Mentor | Filip

### Parallel & Distributed Machine Learning using Parameter Servers and Stratosphere

[Parameter Servers](http://www.cs.cmu.edu/~muli/file/ps.pdf) a promising approach to parallelize certain classes of machine learning algorithms efficiently. For distributed machine learning algorithms that train a model, parameter servers are a way of storing the distributed model and to facilitate fast access and updates to that model. Stratosphere is a system for parallel distributed data processing. Stratosphere covers a broad range of use cases and has many advanced capabilities, including efficient support for parallel iterative algorithms. This coding project would add a parameter server API to the Stratosphere system and create a uniquely efficient platform for distributed machine learning algorithms.

**Expected results**:
  - A prototypical implementation of a parameter server integrated with the Stratosphere Java API
  - An implementation of a few machine algorithms in Stratosphere against the parameter server API
  - A small experimental evaluation comparing the performance of the parameter-server based algorithms against the algorithms based on Stratosphere regular iteration API.

Property | Rating 
--- | --- 
Overall difficulty | +++
Non-coding/engineering | 20%
Language/technology | Java, Distributed Systems, Machine Learning
Possible Mentor | Stephan 

### Port Stratosphere to Reef

[Reef](http://www.reef-project.org/) is a new framework for parallel data processing systems. The goal of this task is to port Stratosphere on top of Reef and see the performance implications. This task is **very challenging** and we will only accept this for a student if she/he proves to be able to successfully do this. We will ask very specific to check your understanding.

Property | Rating 
--- | --- 
Overall difficulty | ++++
Non-coding/engineering | 40%
Language/technology | Java
Possible Mentor | Stephan, Ufuk

### Add Stratosphere Support for Summingbird

**Requires Scala skills!**

[Summingbird](https://github.com/twitter/summingbird) is a tool developed by Twitter to create data analysis jobs in Scala and run them on different platforms (batch processing like MapReduce and stream processing like Storm). Summingbird is extensible to new runtimes. The goal of this task is to allow to run Summingbird jobs with Stratosphere. We expect to see a great performance improvements for Summingbird jobs executed with Stratosphere.

Property | Rating 
--- | --- 
Overall difficulty | ++
Non-coding/engineering | 20%
Language/technology | Strong Scala skills
Possible Mentor | Aljoscha 

### Allow to execute KNIME-flows with Stratosphere

[KNIME](http://www.knime.org/) is an open-source information mining platform. It is [Eclipse](http://www.eclipse.org/)-based and allows to visually create data analysis tasks. These tasks are composed of nodes that provide a certain functionality. These range from simple transformations to machine learning, R (a statistical programming language) or connectors to other systems (databases etc.).
The KNIME evaluations only run within the main memory of a single machine. They are therefore limited in the size of the data analysis task. There is a [commercial provider](http://bigdata.pervasive.com/Partners/KNIME.aspx) for running KNIME-flows on Hadoop. Since Stratosphere has native support for advanced data flow graphs and KNIME-flows are written in Java it should be possible to execute KNIME-analysis jobs with Stratosphere. A Stratosphere-based KNIME engine would allow KNIME users to run their data analysis tasks on very large data sets.

We are in contact with an engineer from the startup behind KNIME who offered us to help if we want to integrate Stratosphere with KNIME.

Property | Rating 
--- | --- 
Overall difficulty | ++
Non-coding/engineering | 20%
Language/technology | Java, Eclipse
Possible Mentor | Robert (with support by a KNIME-employee we know) 

### Eclipse Plugin for Stratosphere development.

Most Stratosphere users are using the Eclipse IDE to develop data analysis jobs. Special IDE support for developing Stratosphere jobs could include the following:
* A button to run a job on a remote server.
* A live-preview of the current plan (using Eclipse's ability to render HTML pages)
* Some tooling to ease common tasks such as creating a new job, testing it, adding operators etc.

Property | Rating 
--- | --- 
Overall difficulty | ++
Non-coding/engineering | 20%
Language/technology | Java, Eclipse, JavaScript, HTML
Suggested Mentor | Robert


### Parallel Debugging Support

We would like to enable Stratosphere developers to debug a job on the cluster just like one that runs locally. While local debugging will eliminate some of your bugs, there are issues hidden in large data sets that a developer can only tackle once the jobs runs on the cluster, crunching away on the actual data.
We envision an Eclipse and/or IntelliJ plugin that allows to user to:
* set (conditional) breakpoints
* step trough code
* inspect local variables and class members
... on all nodes that the job is currently running on.

Property | Rating 
--- | --- 
Overall difficulty | +++
Non-coding/engineering | 5%
Language/technology | Java, Eclipse, IntelliJ
Suggested Mentor | Marcus


### (Add Tachyon support to Stratosphere / Research on HDFS caching) 

**Note**: this has been already implemented outside of GSoC (see https://github.com/stratosphere/stratosphere/pull/512).

Please see on the mailing list regarding this project: https://groups.google.com/forum/#!topic/stratosphere-dev/-QvPxJO1sto

[Tachyon](http://tachyon-project.org/) is a distributed cluster in-memory file system. The first step for this task would simple be adding support for writing to and reading from Tachyon from Stratosphere. This task is relatively simple since we have a nice abstraction for Stratosphere. 
After that you would have to do some research on [HDFS caching](https://issues.apache.org/jira/browse/HDFS-4949) and see how we can use it with Stratosphere.
This task requires skills with distributed systems (commodity hardware clusters) and has a medium difficulty.

Property | Rating 
--- | --- 
Overall difficulty | +
Non-coding/engineering | 10%
Language/technology | Java, Hadoop (HDFS), distributed systems
Possible Mentor | Fabian 

### Other sources for project ideas within our project

Please also see our list of starter jobs: https://github.com/stratosphere/stratosphere/wiki/Starter-Jobs
and issues tagged as enhancements: https://github.com/stratosphere/stratosphere/issues?direction=desc&labels=enhancement&page=1&sort=updated&state=open


## Mentors
* Aljoscha Krettek
* Stephan Ewen
* Fabian Hüske
* Ufuk Celebi
* Robert Metzger

**Candidates (Backup)**: Markus Holzemer, Filip Haase, Alexander Alexandrov