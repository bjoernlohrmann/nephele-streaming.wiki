Name: Frank Wu

Email: wu.yj0616 AT gmail.com

**Synopsis**

I would like to participate in Google Summer of Code 2014 to contribute to the Stratosphere project. Stratosphere project is a general big data analytics platform aiming at providing flexible and efficient data analysis service to the system users. As far as I understand, Stratosphere has already built powerful component for batch data processing with advanced DAG support. However, little has been done to support efficient big stream processing tasks. Different from traditional batch data, streaming data requires optimized internal state management stack as well as efficient fault tolerance strategy. Meanwhile, a stream processing engine should also be aware of the streaming window semantics. Although the current Stratosphere platform has already had the capacity to handle large data flows, it is not well designed for streaming data processing. I would like to contribute to the stream processing component for the Stratosphere project this summer, and investigating some other advanced topics in stream processing such as sampling or online machine learning.

**Background**

I am currently a Ph.D. student in National University of Singapore. Previously, I was a research intern in EMC Labs and Microsoft Research Asia. My research interests include database systems and distributed systems. I have focused on stream processing for more than 1 year and has already built a distributed stream processing which will be released soon.

**Why do I want to work with the Stratosphere community?**

My current background inspires me to investigate deeply on the current big data analytics platforms. I choose to contribute to a open sourced project so as to enhance my understanding and discuss with open source communities. By working with Stratosphere community, I think I could better understand the big picture of big data system stacks and exchange my ideas with other developers. We may also collaborate to do research on the current project and share our mind with other researchers in the database and system communities.

**Deliverables**

**21 APRIL - 19 MAY**
(Required) Read up on the current code as well as Stratosphere in general.

**19 MAY - 27 JUNE (Midterm)**
(Required) Cement understanding of current implementation by developing a small example with Scala/java.
(Required) Implement a stream processing component for Stratosphere based on Storm-like model, with fault tolerance guarantee. Building online sampling and machine learning blocks on top of the stream processing component. Design APIs for stream processing.
(Optional) Investigate the window-based stream processing model, and implement related runtime components (e.g., fault tolerance).

**27 JUNE - 11 AUGUST**
(Required) Incrementally build sampling and machine learning blocks and investigate the optimizer in stream processing.
(Optional) Incrementally build window-based stream processing model and optimize state management and fault tolerance strategies.

**11 AUGUST - 18 AUGUST (Final)**
(Required) Write clear documentation, run thorough tests, and finish administrative tasks.