**Name:** David Gràcia Llobet

**Email:** gruay.dgll@gmail.com

**Github account:** https://github.com/gruay

**Synopsis**

I would really like to participate in the Google Summer of Code 2014 by taking part of a project in the open-source project of Stratosphere. "Stratosphere is the next generation Big Data Analytics Platform. This platform combines the strengths of MapReduce/Hadoop with powerful programming abstractions in Java and Scala and high preformance runtime."[1] Even though you can run Stratosphere in all Hadoop versions, its not so easy for some of them. This is the case for the v1 in which a user with a Hadoop MapReduce v1 cluster wanting to run Stratosphere on his cluster would have to manually setup Stratosphere in his cluster. In order to avoid that I present a project that aims to make Stratosphere runnable in a Hadoop MapReduce v1 cluster without having to make a distributed setup.

The approach I'm suggesting is the following: Stratosphere in MapReduce would be launched, this system would send to Hadoop a map-only MapReduce job that would basically be used to make the mappers try to create a file in HDFS in order to choose which node will host the Stratosphere JobManager, once a JobManager is started the others nodes would start ToskManagers. Once these TaskManagers are running they would need to connect to the JobManager for it to know about them, a possible way to make this connection possible would be having the JobManager share his IP and Port via HDFS (for example, writing it to the file created before).
Once all this is set up, our system would be ready to accept incoming Stratosphere jobs to be executed, this would be done via the Stratosphere in MapReduce launcher.
Once the execution of a job is done, this would be transmitted to the launcher and therefore the user would be communicated of that. Then the user would be able to send another job or shut down the system.
![](http://i.imgur.com/9ZDU4rM.png)

This is a quick sketch of how the system would be when ready to receive Stratosphere Jobs. We can see that in this example we send a MapReduce job with 4 mappers, 3 of which would become Workers and the remaining would be the Master. In this case the top left node was the first one to write a file in the HDFS, hence it became the master, the other mappers are the workers, these would then communicate with the master. Once this setup process is done, the launcher would accept Stratosphere Jobs that would be sent to the master.
Some aspects of the project I think deserve to be mentioned:
* The security aspect of this project has to be handled carefully and firmly tested, for example, we have to make sure a has access only to those files that he's allowed to see.
* This system has to be simple to use for there user, mainly because what this project will enable is already possible, but requires the user to configure the cluster, so making Stratosphere in Hadoop MapReduce v1 complex to use would defeat the purpose of the project. This will include documentation, not only on the coding level but also on the usage level (manuals, examples, etc) and trying to keep the user-computer interaction as simple as possible.

A similar approach has already been done by Spark in their SIMR (Spark in MapReduce[2]).
Their approach consists in executing SIMR in the Hadoop cluster with the Spark job as parameter. Then this job is shipped to the nodes which once have the dependences and the job ready to be executed, elect a leader via HDFS as the Spark driver and the job driver is executed. Once the job is finished the SIMR scheduler can shut down all the executors.

**How would the community benefit from this?**

The benefits from this project would be for those users that have a Hadoop MapReduce v1 cluster already running and that want to use Stratosphere without having to configure his cluster.

**About me**

I graduated from la Facultat d'Informàtica de Barcelona (FIB [3]) last June in a Degree in Computer Science.
Nowadays I'm a second semester student of the Master Erasmus Mundus of Information Technologies For Business Intelligence (IT4BI [4]). Next semester I'm going to study in the Technische Universität Berlin in the specialization "Distributed and Large-Scale BI", as Volker Markl suggested I think this GSoC would help me start and expand my knowledge in Stratosphere and Scala, which I'm going to be using next September. And this could also be an opportunity for me to have my Master Thesis within the Stratosphere project.

My Java experience consists of my degree as it was the most used programming language in my program and some personal projects not related with the university. My Hadoop and Scala knowledge go as far as doing some toy projects and online courses.

**Deliverables**

*Until the 19th May*

* Understand the Stratosphere system, focusing on the system architecture that will have to be moved to the cluster. (Required)
* Understand the SIMR system focusing on what can be applied to this project. This will include not only SIMR's code but also looking at its issues on github in order to learn as much as possible from the problems they had too. (Required)
* Refresh Hadoop MapReduce v1 knowledge. (Required)

*19 May - 27 June (Midterm)*

* Implement the Stratosphere in MapReduce launcher. (Required)
* Implement the initial Mapper job that would be sent to the cluster. (Required)
* Implement the communication between the workers and the master, i.e. finding it. (Required)
* Implement the Stratosphere job shipping. (Required)

*27 June - 11 August*

* Support for security issues. (Required)
* Refine the system: finishing open tasks from previous deliverables, implementing the shutting-down of the system, etc. (Required)
* Fully testing the system as a whole. (Required)

*11 August - 18 August*

* Complete the code's documentation that has been done during the project, making sure everything is fully clear in case future work would be needed. (Required)
* Write examples and manual for the user. (Required)
* Add more tests. (Optional)

*Acknowledgements*

This proposal has been possible thanks to the helpful help from the Stratosphere developers that have had a lot of patience with me. The discussion about my proposal and contribution can be found here: https://groups.google.com/forum/#!topic/stratosphere-dev/CVkUWLbxREQ

**References**
* [1] Stratosphere website: http://stratosphere.eu/
* [2] SIMR website: http://databricks.github.io/simr/
* [3] FIB website: http://www.fib.upc.edu/en.html
* [4] IT4BI website: http://it4bi.univ-tours.fr/