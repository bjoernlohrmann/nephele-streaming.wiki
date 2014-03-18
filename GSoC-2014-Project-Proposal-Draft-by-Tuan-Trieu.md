**Proposal Title:**
Implementing Streaming K-means algorithm for Stratosphere

**Contact**

Name: Tuan Trieu

Email: tuanta.ict@gmail.com

Github: tuantrieu (https://github.com/tuantrieu)

**Motivation**

Stratosphere is a platform for big data analytics. Building a library of algorithms or a tool for big data analytics would certainly make Stratosphere more popular and have larger impact.

I would like to implement Stream K-means algorithm as one of the first algorithms for the library during this summer. This is a starting point for me to learn about Stratosphere, after that I will implement more algorithms for big data analytics to complete this library.

I plan to make a career in machine learning, big data analytics, so that I consider this a very good chance for me to learn big data and deepen my knowledge in machine learning.

**Why is Streaming K-means?**

Streaming K-means is a popular and widely used algorithm to do clustering online or very large datasets. This algorithm is suitable for Stratosphere as its main operators are map and reduce.

**The goals of project:**

* 	A complete implementation of Streaming K-means that the code is well documented and tested.
 	The implementation also offers one additional feature is suggesting outliers to users

*  	A documentation defines input format and output format

*  	One or two concrete examples

*  	A performance comparison to Mahout’s implementation

**Technical details:**

The implementation will base on this paper:
http://papers.nips.cc/paper/3812-streaming-k-means-approximation.pdf

   * Divide and conquer strategy

![](https://github.com/tuantrieu/MISC/blob/master/Untitled.png?raw=true)


   * K-means#:

This algorithm is different from the original K-means in seeding phase. There are k steps in the seeding phase. At step 1, log(k) * 3 points are picked randomly. Then each step chooses log(k) *3 centers independently by picking a point with probability proportional to the distance of the point from its nearest previously chosen centers.

   * K-means++:

K-means++ is also similar to K-means#. The seeding phase also has k step. The first step picks a point randomly. Then, at step i, a center is chosen by picking a point with probability proportional to the distance of the point from its nearest (i-1) previously chosen centers.

   * Input datasets: UCI Machine Learning Repository
https://archive.ics.uci.edu/ml/datasets.html

**Deliverables**

*   Up until 19 May

      1. Understanding Stratosphere’ programming model 

      2. Coding some small examples

      3. Checking out Mahout’s Streaming K-means implementation


*  19 May – 23 June
      - Finishing coding Streaming K-means

*   23 June – 7 July
      - Running thorough tests and fixing bugs

*   7 July – 28 July
      - Writing documentations and concrete examples

*   28 July – 18 August
      - Comparing performance to Mahout’s implementation

**Background**

I am a graduate student in Computer Science at University of Missouri-Columbia, USA. I have taken graduate level courses in algorithms, machine learning and optimization at my school so that I believe that my knowledge is sufficient to implement machine learning/data mining algorithms well .I am also a certified Java Programmer SE 6 with 3 years of Java coding at a software development company after getting my bachelor degree. 

My weakness is that I don’t have experience with big data, Hadoop and Stratosphere. But I have been learning a lot since I get in involve in Stratosphere.

**My involvement with Stratosphere**

I have involved in some discussion and fixing issues:

https://github.com/stratosphere/stratosphere/issues/518

https://github.com/stratosphere/stratosphere/pull/582

https://groups.google.com/forum/#!topic/stratosphere-dev/mvZjhugu_p8

https://groups.google.com/forum/#!topic/stratosphere-dev/96Z0ZmmX7V4

