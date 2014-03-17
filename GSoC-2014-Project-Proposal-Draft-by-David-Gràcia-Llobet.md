**Name:** David Gràcia Llobet

**Email:** gruay.dgll@gmail.com

**Github account:** https://github.com/gruay

**Synopsis**

I would really like to participate in the Google Summer of Code 2014 by taking part of a project in the open-source project of Stratosphere. "Stratosphere is the next generation Big Data Analytics Platform. This platform combines the strengths of MapReduce/Hadoop with powerful programming abstractions in Java and Scala and high preformance runtime."[1] Even though you can run Stratosphere in all Hadoop versions, its not so easy for some of them. This is the case for the v1 in which a user with a Hadoop MapReduce v1 cluster wanting to run Stratosphere on his cluster would have to manually setup Stratosphere in his cluster. In order to avoid that I present a project that aims to make Stratosphere runnable in a Hadoop MapReduce v1 cluster without having to make a distributed setup.

The approach I'm suggesting is the following: Stratosphere in MapReduce would be launched with the Stratosphere job to be done. This would be sent to the cluster, and once the master node is chosen the job would get shipped to it...

A similar approach has already been done by Spark in their SIMR (Spark in MapReduce[2]).
Their approach consists in executing SIMR in the Hadoop cluster with the Spark job as parameter. Then this job is shipped to the nodes which once have the dependences and the job ready to be executed, elect a leader via HDFS as the Spark driver and the job driver is executed. Once the job is finished the SIMR scheduler can shut down all the executors.


**How would the community benefit from this?**


**About me**

I graduated from la Facultat d'Informàtica de Barcelona (FIB [3]) last June in a Degree in Computer Science.
Nowadays I'm a second semester student of the Master Erasmus Mundus of Information Technologies For Business Intelligence (IT4BI [4]). Next semester I'm going to study in the Technische Universität Berlin in the specialization "Distributed and Large-Scale BI", as Volker Markl suggested I think this GSoC would help me start and expand my knowledge in Stratosphere and Scala, which I'm going to be using next September. And this could also be an opportunity for me to have my Master Thesis within the Stratosphere project.

My Java experience consists of my degree as it was the most used programming language in my program and some personal projects not related with the university. My Hadoop and Scala knowledge go as far as doing some toy projects and online courses.

**Deliverables**

*Until the 19th May*

Understand the Stratosphere project internals.

Understand the SIMR project internals and relate it to the Stratosphere project.

*19 May - 27 June (Midterm)*

Work on the implementation of Stratosphere in MapReduce v1 based on the knowledge adquired from the previous phase.

*27 June - 11 August*

Fully testing the project, making sure there is no problem with the final implementation.

*11 August - 18 August*

Work on the code documentation and making sure everything is clear in case future work would be necessary.

**References**
* [1] Stratosphere website: http://stratosphere.eu/
* [2] SIMR website: http://databricks.github.io/simr/
* [3] FIB website: http://www.fib.upc.edu/en.html
* [4] IT4BI website: http://it4bi.univ-tours.fr/