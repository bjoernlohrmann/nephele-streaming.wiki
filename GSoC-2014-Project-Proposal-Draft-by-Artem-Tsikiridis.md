**Name:** Artem Tsikiridis

**Emails:** tsekis79@gmail.com

**Synopsis**

I would really like to participate in Google Summer of Code this year. Stratosphere is a high-performance Big Data  Analytics Platform combining elements of MapReduce/Hadoop and powerful programming abstractions of Java and Scala. Despite the fact that Stratosphere has already achieved significant reputation and visibility throughout the Big Data community it is important that the platform interacts with other Big Data systems that are highly usable in a transparent way. Since Apache Hadoop is one of them, my project proposal for Stratosphere and GSoC 2014 is to implement an abstraction layer for Apache Hadoop on top of Stratosphere, so that a user may run Hadoop jobs on Stratosphere without changing a single line of code.

**How would the community benefit from this?**

1. Bob is a Software Developer that uses Hadoop to write map-reduce jobs and efficiently analyze the logs of the company's website. The execution of the tasks is happening in the company's in-house infrastructure regularly. The logs are a vital source of monitoring for the website's backend. However, he is informed by John, the company's system administrator, that the company has decided to support Stratosphere in their local infrastructure instead of Apache Hadoop to benefit from its high performance run-time for the whole organization. Since Bob really needs to keep working on the website and the logs are of vital importance for development decisions, he becomes concerned that this may become a blocker for the development and maintenance of the company's website as there are many analysis jobs and it may take a while to make them Stratosphere-compliant. However, John informs Bob that he should not worry about it at all, since Stratosphere has a Hadoop abstraction layer in place and all he needs to do is update his deployment script without changing a single line of code in the jobs. Bob is greatly relieved by this.
2. Sam is a Big Data Engineer that supports the Big Data infrastructure of an organization. The company extensively uses the Hadoop Ecosystem (Pig, Hbase) relying heavily on the Hadoop/Mapreduce engine. However, after understanding the use cases of Big Data analysis in his organization and personal research Sam has been coming to the conclusion that Stratosphere may add value to them. With the Hadoop Abstraction Layer in Stratosphere, his job to introduce Stratosphere to their organization without affecting the end-users (e.g. Data Scientists who use Pig) is becoming much easier than he expected.
3. Alice is a researcher in the field of Big Data systems. She would really like to try Stratosphere for some tests. However, she is not very familiar with the PACT programming paradigm in comparison to MapReduce with which she has been working for a while. She becomes interested by the fact that there is a Hadoop Abstraction layer and tries her Mapreduce tests on Stratosphere. Alice quickly becomes acquainted to Stratosphere and gradually begins porting her Hadoop jobs to Stratosphere. She may now write novel jobs and overcome some limitations of the Mapreduce programming paradigm. Alice is now convinced that by using Stratosphere to full extent, the frontiers of her research will definitely become more broad.

**About me**

I am currently an intern in  software development  at CERN. Our team is running a service based on www.invenio-software.org called INSPIRE (www.inspirehep.net).  I'm working with Python, SQLAlchemy abstraction, integration with MongoDB and Flask and I am responsible for the efficiency of two db daemons in production. Last summer, I was also at CERN, working on Helix-Nebula, a cloud-computing project and mainly on Openstack's EC2 interface.

Moreover, during the course of my studies  I've been occasionally working as an undergraduate research assistant at the ISTLab of my home university (Athens University of Economics and Business). We have been working with Hadoop and it's integration with key-value stores (Memcached, Redis etc.) and our own solutions. This project has given me a certain familiarity with Hadoop and its ecosystem and generally java development (Java Remote API, serialization mechanisms etc.). 

My github account: https://github.com/atsikiridis

My stackoverflow profile: http://stackoverflow.com/users/2568511/artem-tsikiridis (I try to be as active as possible in Hadoop-related questions at the stackoverflow community)

Finally, I am finishing my undergraduate degree in Operations Research and Computing from AUEB, Athens, Greece.

**Deliverables**


*21 April - 19 May*


1. Understand Stratosphere as much as possible. Focus on the job execution APIs. (week 1)

2. Understand fully the work that has already been done on the wrappings of Hadoop's input formats (https://github.com/stratosphere/stratosphere/tree/master/stratosphere-addons/hadoop-compatibility) and the status of the on-going work on output formats. These are crucial in order to implement any wrappers for Hadoop interfaces. Decide if it is a necessity to assist to the development of outputformats. (week 2)

3. Act accordingly to the status of Outputformats. Finally create a checklist of the Hadoop interfaces that are supported by the 'mapred' API of Hadoop 2.

for each Hadoop interface supported by mapred (e.g. map/reduce/combine/ clean up tasks, Comparators, Distributed Cache etc.)

   Question: Is there a direct mapping of actions to carry out the work of the Hadoop interface in Stratosphere? 

   If the answer is yes, write down how

   else  ask the community if the current codebase can be modified so that this can be supported and then write down how.

(weeks 3 - 4)

*19 May - 27 June (Midterm)*

1) Work on the Hadoop tasks, their Context and the mapping of Hadoop's Configuration to the one of Stratosphere. By successfully bridging the Hadoop tasks with Stratosphere, we already cover the most basic Hadoop Jobs. This can be determined by running some popular Hadoop examples on Stratosphere (e.g. WordCount, k-means, join) (4 - 5 weeks)

2) Understand how the running of these jobs works (e.g. command line interface) for the wrapper. Implement how will the user run them. (1 - 2 weeks).

*27 June - 11 August*

1) Continue wrapping more "advanced" Hadoop Interfaces (Comparators, Partitioners, Distributed Cache etc.) There are quite a few interfaces and it will be a challenge to support all of them. (5 full weeks)

2) Profiling of the application and optimizations (if applicable)

*11 August - 18 August*

Write documentation on code, write a README with care and add more unit-tests. (1 week)

*Acknowledgement*

This proposal has been shaped after the very helpful info from the developers of Stratosphere. Thank you! Our discussion is here: https://groups.google.com/forum/#!topic/stratosphere-dev/qYvJRSoMYWQ


