Name: Mátyás Manninger

Email: matyas.manninger AT gmail.com

### Synopsis

My intetion with the participation in this year's Google Summer of Code is the desire to contribute to the Stratosphere project. Stratosphere is a big data platform providing support for a wide range of analytics problems. The batch component bears two outstanding advantages in comparison with the industry standard Hadoop system. Sratosphere provides native support for multiple data sources and for holding data in memory between batch computation phases (in Stratosphere these are called second order functions, in Hadoop one would need to chain together multiple MapReduce jobs to implement the same logic). As a consequence Stratosphere generalizes batch computation flow in a form of a DAG. 

Twitter Summingbird is the first known open-source implementation of the Lambda Architecture proposed by Nathan Marz. [1] Fundamentally this approach unifies batch and streaming data systems constructing a big data platform with the ability to deal with PetaBytes of data whith low latency guarantee. Summingbird builds on Scalding (which is a Scala API for the Cascading application framework on top of Hadoop) and Storm as the batch and streaming components. A port of the batch computation to Stratosphere could be benefitial in the sense that Stratosphere's DAG model is much closer to the streaming topologies motivated by the Actor computatinal model [2] that most of the cutting-edge streaming frameworks use as of today than Hadoop. To provide further room for development I've recently learned that Startosphere is going to provide an API for streaming computation in the near future.

### Background

I am currently a BSc student at the Eötvös Loránd University of Sciences, Budapest, Hungary. My main field of interest right now is functional programming, I'm adept at Haskell and Agda. I did some research about lenses in functional programming. To broaden my language skills I've been practicing Scala for over a year now and as a result I also have same experience writing Java code.

### Why do I want to work with the Stratosphere community?

I happen to personally know the Hungarian members of the Stratosphere Streaming development team and I had the pleasure to meet Aljouscha who is responsible for the Satratosphere Scala API development in October when he visited Budapest to give a talk on Stratosphre. Since then I have developed an interest in big data systems and I am eager to put my Scala skills into use in this field.

### Deliverables

### Up until 19 MAY

* (Required) Develop a sufficient understanding of the Scala API of Stratosphere and Summingbird, implement a Scala example in both systems. 

**Comments:** In this phase it is crucial to understand the way both APIs work. The Stratosphere Scala API can serve as a good example to porting a Scala API to the functionality of Stratosphere.

### 19 MAY - 27 JUNE (Midterm)

* (Required) Implement the port of the Summingbird batch layer to Stratosphere.  
* (Optional) Investigate the Algebird library which provides most of the nice functional programming logic for summingbird.

**Comments:** "Translating" the code of Summingbird to Stratosphere Scala will be challenging in the sense that the former one goes through Scalding and Cascading before actually hitting Hadoop. Luckily the abstraction that Cascading provides is actually rather similar to Stratosphere thus providing some simplification. For the further design of the lambda architectured system the fault-tolerance of this layer will be essential, which to the best of my knowledge is a bit lacking as of now - and is a top priority development branch at the main Stratosphere project, so I hope that this layer can provid rock solid fundementals as a substitution for Hadoop. 

### 27 JUNE - 11 AUGUST

* (Required) Implement the port of the Summingbird streaming layer to Stratosphere Streaming.
* (Optional) Provide the connection between the batch and streaming systems.

**Comments:** From the speed of the development demonstrated by the streaming team it is safe to conclude that a Stratosphere Streaming library will be available at the end of June that I can use as a basis for porting streaming. This way Stratosphere could provide a uniform base for a lambda architectured framework.

**11 AUGUST - 18 AUGUST (Final)** (Required) Write clear documentation, run thorough tests, and finish administrative tasks.

### Reference

* [1] Nathan Marz & James Warren: Big Data, Manning Publications, 2014 (est.)
* [2] G. Agha, Actors: A Model of Concurrent Computation in Distributed Systems. Cambridge, MA, USA: MIT Press, 1986.