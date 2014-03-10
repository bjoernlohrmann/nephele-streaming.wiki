Name: Frank Wu

Email: wu.yj0616 AT gmail.com

**Synopsis**

I would like to participate in Google Summer of Code 2014 to contribute to the Stratosphere project. Stratosphere project is a general big data analytics platform aiming at providing flexible and efficient data analysis service to the system users. As far as I understand, Stratosphere has already built powerful component for batch data processing with advanced DAG support. However, little has been done to support efficient big stream processing tasks. Different from traditional batch data, streaming data requires optimized internal state management stack as well as efficient fault tolerance strategy. Meanwhile, a stream processing engine should also be aware of the streaming window semantics. Although the current Stratosphere platform has already had the capacity to handle large data flows, it is not well designed for streaming data processing. I would like to contribute to the stream processing component for the Stratosphere project this summer, and investigating some other advanced topics in stream processing such as sampling or online machine learning.

**Background**

I am currently a Ph.D. student in National University of Singapore. Previously, I was a research intern in EMC Labs and Microsoft Research Asia. My research interests include database systems and distributed systems. I have focused on stream processing for more than 1 year and has already built a distributed stream processing which will be released soon.

**Why do I want to work with the Stratosphere community?**

My current background inspires me to investigate deeply on the current big data analytics platforms. I choose to contribute to a open sourced project so as to enhance my understanding and discuss with open source communities. By working with Stratosphere community, I think I could better understand the big picture of big data system stacks and exchange my ideas with other developers. We may also collaborate to do research on the current project and share our mind with other researchers in the database and system communities.

**Deliverables**

**Up until 19 MAY**
* (Required) Read up on the current code as well as Stratosphere in general, understand the current implementation by developing a small example with Scala/java. 

**Comments:** Pay special attention to iterative processing, since currently few system supports iterative processing on streaming data. Stratosphere supports both bulk iterations and incremental iterations [1], however currently this model is not extended to stream processing environment. A system that supports iterative and incremental processing on streaming data is Naiad [2], which we may follow.

**19 MAY - 27 JUNE (Midterm)**
* (Required) Implement a stream processing component for Stratosphere based on Storm-like model, with fault tolerance guarantee.  Building online sampling and machine learning blocks on top of the stream processing component. Design APIs for stream processing.
* (Optional) Investigate the window-based stream processing model, and implement related runtime components (e.g., fault tolerance).

**Comments:** Implementing a stateless stream processing component would not confront much difficulty since we can directly extend the current Stratosphere model without much change. One difficult operator in stream processing engine is join operator. We need to investigate how to correlate multiple input streams in one operator. Particularly, We can delve into the problem how to support machine learning in streaming scenario. Most machine learning algorithm are iterative. Stratosphere system handles iterative computation by setting a synchronization fence for each iteration. However, such synchronization fence should be removed in stream processing scenario. To stream processing, fault tolerance is particularly important, since stream processing jobs are usually long-running. Storm ensure at-least-one-time fault tolerance by building a centralized acker. However, I suggest dependency tracking strategy [3] to handle the fault tolerance issue, since it may benefit the stateful operator in the future version. Stratosphere also contains an optimizer level to compile high-level programming language to underlying system runtime. We may need to understand how the optimizer can work in the stream processing environment.

**27 JUNE - 11 AUGUST**
* (Required) Incrementally build sampling and machine learning blocks and investigate the optimizer in stream processing.
* (Optional) Incrementally build window-based stream processing model and optimize state management and fault tolerance strategies.

**11 AUGUST - 18 AUGUST (Final)**
(Required) Write clear documentation, run thorough tests, and finish administrative tasks.

**Reference**
* [1] Spinning Fast Iterative Data Flows, VLDB 2012.
* [2] Naiad: A Timely Dataflow System, SOSP 2013.
* [3] TimeStream: Reliable Stream Computation in the Cloud. Eurosys 2013.