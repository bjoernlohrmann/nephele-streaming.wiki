**Name:** David Gràcia Llobet

**Email:** gruay.dgll@gmail.com

**Github account:** https://github.com/gruay

**Synopsis**

I would really like to participate in the Google Summer of Code 2014 by taking part of a project in the open-source project of Stratosphere. "Stratosphere is the next generation Big Data Analytics Platform. This platform combines the strengths of MapReduce/Hadoop with powerful programming abstractions in Java and Scala and high preformance runtime."[1] Right now Stratosphere can indeed combine the strengths of Hadoop MapReduce but not of all its versions, it can't be run on Hadoop MapReduce v1. So I propose for my project to consist in making Stratosphere able to be run on MapReduce v1 clusters.

This would be done following the same approach as followed by Spark in their SIMR (Spark In MapReduce[2]). 
Based in their approach I would propose a system that would consist of only mappers that once in their respective nodes would get the Stratosphere job to execute. Once each machine would be ready, a leader would be selected using HDFS. Once the job is done the machines would need to be able to be shut down by the leader.

**How would the community benefit from this?**

With this, Stratosphere would fully support Hadoop MapReduce, in all its versions, this would allow the user community of this platform to not be forced to change their system in order to run Stratosphere in their cluster.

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