**GSOC 2014 Proposal - Enhance Stratosphere's Monitoring Capabilities**

Name    : Rajika Kumarasiri

Email   : rajika.kumarasiri@gmail.com

Github  : danrk ([https://github.com/danrk](https://github.com/danrk))


**Synopsis**

The goal of this project is to enhance the monitoring capabilities of Stratosphere using JMX. The project will provide a JMX service which will expose real time statistics of various components via JMX, so that any JMX client can view those statistics.

**Benefits to the community** 

Once JMX support is added into Stratosphere, its various statistics such as total number of input/output records per operator, memory consumptions, avg. processing time per UDF invocation or number of remote bytes reads can be monitored via JMX and because of this fact Stratosphere can be monitored from any monitoring platform which supports JMX (such as http://www.zabbix.com/, http://ganglia.sourceforge.net/). And also this feature will ease the performance debugging of parallel jobs (e.g., to detect data skew).

**Technical Details**

In order to implement the JMX support in Stratosphere there are two aspects that need to be implemented. First there should be a JMX service which will start together with the Stratosphere server (JobManager). This service will act as a JMX statistics register. This JMX service will have an easy to use API to register statistics. Each component who is interested (for example TaskManager or JobManager itself) to expose its statistics will collect them into a MBean and will register that into the JMX service(register). The JMX register can be viewed by any JMX client. The JMX service(register) will be accessed (via a Java API) to read the collected statistics and then those will be displayed in the web-component. Below diagram shows the interactions between these components. 

![](https://raw.github.com/danrk/misc/master/s-arc.png)

Based on the above description following sub tasks(deliverables) must be implemented. 

1. Implement the JMX service in JobManager to collect the MBeans in the cluster.
2. Implement the MBeans(for JobManager’s internal states such as execution states of a task),system related statistics and MBeans collectors. 
3. Implement the JMX service client, MBeans and collectors in TaskManager. 
4. Improve the web-component to visualize the statistics from JMX service collected from JobManager(master) and TaskManager(s)(workers).
5. Build a unified REST interface exposing the JMX service. 

**JMX service in JobManager to collect the MBeans in the cluster**

The JMX service is the central component which collect various statistics in Stratosphere platform. Clients will send their collected statistics into this service where this service will persist them and provide an API to access those statistics. The JMX service will be implemented as a JMX connector. In order to do this we need to have a local RMI registry(JNDI) port. If the JMX server connector shall be used in a firewalled environment, additionally a fixed RMI port should be provided and both ports should be opened in the firewall. Configuration options will be given to configure the two ports(assume default ports in case of missing configurations) and the JMX server connector url at Stratosphere start up will look like below. A configuration options will be provided to turn off this JMX service.

``service:jmx:rmi:///jndi/rmi://<hostname>:<jndiPort>`` - JMX URL used if only JNDI port is provided.

``service:jmx:rmi://<hostname>:<rmiPort>/jndi/rmi://<hostname>:<jndiPort>`` - JMX URL used if JNDI port and RMI port are provided.

Then there will be a 'MBeanRegister' API which will actually register various MBeans at various locations in JobManager and TaskManager  into the above JMX server connector. It's API will look like below.

MBeanRegistrar#registerMBean(Object mBeanInstance, String id)

MBeanRegistrar#unRegisterMBean(String id)

Using this 'MBeanRegistrar' API, other components will be able to register their MBeans into the MBean server. Below is the code fragment which shows how to create the JMX connector for the JMX service. In order to access the JMX service internally (for accessing the statistics) a Java API will be provided. 

```Java
   try {

            String jmxURL = "service:jmx:rmi://";

            if (rmiPort > 0) {
                jmxURL += hostName + ":" + rmiPort;
            }
            jmxURL += "/jndi/rmi://" + hostName + ":" + jndiPort + "/marmotta";

            JMXRMIRegistryController.getInstance().createLocalRegistry(jndiPort);

            JMXServiceURL url = new JMXServiceURL(jmxURL);

            MBeanServer mbs = ManagementFactory.getPlatformMBeanServer();
            connectorServer = JMXConnectorServerFactory.newJMXConnectorServer(
                    url, new HashMap<String, Object>(), mbs);

            try {
                connectorServer.start();
            } catch (IOException ex) {
                log.warn("Cannot start JMXConnectorServer on " + jmxURL, ex);
            }
            log.info("Management using JMX available from '" + jmxURL + "'.");
   } catch (Exception e) {
            log.error("Could not start the JMX connection", e);
   }

```

**MBeans(for JobManager’s internal states such as execution states of a task), system related statistics and MBeans collectors**

The JMX statistics infrastructure will be used to collect the system-related run-time statistics and user-related metrics in the system. Some of the interested system-related statistics are given below.

1. CPU utilization.
2. Memory utilization.
3. Network utilization. 
4. Disk utilization.
5. Network connections.

An example MBean to represent systems statistics related to memory consumption is given below. 

```Java
public interface SystemStatisticsMBean {

    public String getJavaVersion();
    public String getOSName();
    public String getOSVersion();
    public long getFreeMemory();
    public long getMaxMemory();
    public long getTotalMemory();

}


public class SystemStatistics implements SystemStatisticsMBean {

    @Override
    public String getJavaVersion() {
        return System.getProperty("java.version");
    }

    @Override
    public String getOSName() {
        return System.getProperty("os.name");
    }

    @Override
    public String getOSVersion() {
        return System.getProperty("os.version");
    }

    @Override
    public long getFreeMemory() {
        Runtime rt = Runtime.getRuntime();
        return rt.freeMemory() / (1024 * 1024);
    }

    @Override
    public long getMaxMemory() {
        Runtime rt = Runtime.getRuntime();
        return rt.maxMemory() / (1024 * 1024);
    }

    @Override
    public long getTotalMemory() {
        Runtime rt = Runtime.getRuntime();
        return rt.totalMemory() / (1024 * 1024);
    }
}
```
The above statistics can be seen from the JConsole as follows. 
![](https://raw.github.com/danrk/misc/master/jconsole-s.png)

In order to monitor the above system related parameters I am proposing to use a combination of a platform MBeans([http://docs.oracle.com/javase/7/docs/technotes/guides/management/overview.html](http://docs.oracle.com/javase/7/docs/technotes/guides/management/overview.html)) and a JNI library. The JNI library  I am proposing is SIGAR,(https://support.hyperic.com/display/SIGAR/Home) a Apache 2.0, well-maintained(https://github.com/hyperic/sigar) JNI library which is used by some other popular open source projects as well.In order maintain/distribute the JNI library with Stratosphere, we can compile the shared library (or dll) of JNI library for popular platforms(Linux, MacOSX) + Java API jar and have it inside stratosphere-dist/src/main/stratosphere-bin/bin/native(in the main source tree) and just bundle that into the distribution at compile time. Due to some reason if the JNI library is not available the metrics that depends on this library will be turned off(with a info level log for information). I am planning to discuss other options with Stratosphere community and pick the best option. The others statistics(such as active thread count) will be implemented into the application logic itself.Since JobManager resides within the same Java process as the JMX service these MBeans will use the mentioned ‘MBeanRegistrar’ API (MBeanRegistrar#registerMBean(Object mBeanInstance, String id)) to persist the MBeans into the JMX service. 

In order to expose the JobManager’s internal states via JMX those statistics first need express using MBeans. Similar MBeans representing the JobManager’s internal states will be developed. Following are some of the example statistics of JobManager that are expected to expose (basically performance metrics). 

1. Execution graph.
2. CPU utilization.
3. Active Thread count. 
4. States of the states of the distributed tasks (running, starting, finished, failed )

Another key point of these MBeans is their ability to accumulate statistics over a time. This feature will collect statistics similar to below ([https://github.com/stratosphere/stratosphere/issues/456](https://github.com/stratosphere/stratosphere/issues/456)) over a period of time. Again MBeans will be produced which will accumulate statistics over time and they will be used to persist the accumulated statistics  in the JMX service.  

1. total number of input / output records per operator
2. histogram of input/output ratio of UDF calls
3. histogram of number of input records per reduce / cogroup UDF call
4. histogram of number of output records per UDF call
5. histogram of time spend in UDF calls
6. number of local and remote bytes read (not via accumulators)

Stratosphere already have implemented the accumulators(in stratosphere-core\src\main\java\eu\stratosphere\api\common\accumulators) in order to collect some statistics and these accumulators will be used to produce the user-related metrics. So above statistics list will be collected via accumulators. Currently couple of statistics are collected in JobClient in Stratosphere run-time after the job completion and this has to be extended to support the above list and any other interested statistics.    

A possible library that can be used for this project is http://metrics.codahale.com/getting-started/ and I will be doing more investigation into that and the possibility of using/re-using this for this project.

_Note:I will work with the Stratosphere community to decide the other additional statistics that need to expose from each components. Above are the initial set of statistics._


**Implement the JMX service client, MBeans and collectors in TaskManager**

One another major component that’s interested in exposing statistics is the TaskManager component. Similar to exposing JobManagers statistics using MBeans, MBeans related to local performance metrics of TaskManager will be developed. Note that some time it’s possible that TaskManager runs on a separate JVM process than the JobManager. In order to send the collected statistics a client for the JMX service will be developed and the responsibility of this client is to send the collected statistics (MBeans) to the central JMX service. This client is denoted as “JMX service client” in the architecture diagram above. Once the MBeans collected the statistics MBeans collectors in TaskMaanger will forward them to the JMX service using the JMX service client. There will be a configuration to turn off these statistics collectors at the TaskManager level(see the last paragraph in this section). Where necessary these MBeans will be developed to denote aggregated statistics (for example the CPU utilization of all cluster nodes combined).  Following are some example statistics of TaskManager that are expected to expose and those will be extended incrementally to expose the other statistics.
 
1. Task execution state.
2. Task submission results.
3. Number of input/output records of an operator.
4. Various TaskManage runtime information.
5. Other runtime information of task execution.

First and the second item from the above list are already being sent to JobManager. And those statistics will be collected in JobManager. 

A code fragment which shows how the JMX service client will be implemented is given below. 

```Java
String serviceURL =
"service:jmx:rmi:" +
"//localhost/jndi/rmi://localhost:1099/startosphere"; // the connector URL in JMX service in  #1
MBeanServerConnection conn = null;

 try {
        ObjectName mbeanName = new ObjectName("stratosphere.eu:type=Hello");
        Hello mbean = new Hello();
  	JMXConnector connector = JMXConnectorFactory.connect(new JMXServiceURL(serviceURL));
  	conn = connector.getMBeanServerConnection();
        conn.createMBean(mbean, meanName);  // query to see if this MBean is already registered
Catch(Exception e) {
    log.error(“Do something with the error”, e);
}
```
_Note:I will work with the Stratosphere community to decide the other additional statistics that need to expose from each components. Above are the initial set of statistics._

The whole statistics collection infrastructure will operate under three monitoring stages. That's No Monitoring, Standard Monitoring, Full Monitoring in order to reduce the affect of monitoring on the system performance. In order to achieve this the statistics collectors(both in JobManager and TaskManager) will be designed to operate in three states; no-monitoring, standard-monitoring and full-monitoring. User will be given the configuration option to configure each statistics collector in each component to configure under these states. At the system start up statistics collector infrastructure will initialize each of the collectors based on the configurations. By default no-monitoring will be assumed.  

**Improving the web-component to visualize the new statistics collected from JMX**

In this step the existing web-component will be extended to visualize the newly exposed statistics in JobManager and Task Managers or other interested components. For example in order to display the new JobManager statitics I am going to extend the file startso-runtime/resources/web-docs-infoeserver/index.html. There will be another table for JobManager statistics (under JobManager left hand tab) and a separate tab for TaskManager similar to JobManager. When user clicks the TaskManager tab,  that page will appear with TaskManager stats. The web-component will consume the Java API of JMX service to access the statistics. This Java API will be developed in #1. This work will be done using Bootstrap, Javascript and HTML. I am planning to improve the web interface iteratively based on the community inputs.

**Build a unified REST interface exposing the JMX service**

This section will implement a generic REST API to access the JMX service in order to consume the statistics. The REST API will use the Java API developed in #1 to access the statistics from the JMX service. This feature will be implemented based on the availability of the time.  

**Deliverables**

**21 April - 19 May**
* (Required) Understand Stratosphere application logic, flow and source code. 
* (Required) Refresh knowledge on Boostrap framework.
* (Required) Initial version of the JMX service(sub-task #1).
* (Required) Initial version of the Java API for the service.
* (Required) Initial version of the JMX service client(sub-task #3).

**19 May - 9 June**
* (Required) Finish implementing the JMX service(sub-task #1), JUnit test cases.
* (Required) Implement JMX MBeans and MBeans collectors for JobManager statistics(sub-task #2), and JUnit test cases.

**9 June - 27 June(Midterm)** 
* (Required) Finish implementing the JMX service client, JUnit test cases (sub-task #3). 
* (Required) MBeans and MBeans collectors in TaskManager(sub-task #3), and JUnit test cases.

**27 June - 17 July** 
* (Required) Implement the web-component(sub-task #4)

**17 July - 11 August**
* (Required) Write the documentation for new features and finish any pending items from sub tasks #1, #2, #3 or #4. 

**11 August - 18 August(Pencils down)**

I may have to finish any remaining work from the previous tasks and if not I will work on the below optional tasks.
* (Optional) Write a guide describing how to configure new JMX features of Stratosphere to use with zabbix (http://www.zabbix.com/) monitoring tool so that Stratosphere can monitor from zabbix.  
* (Optional) Implement the REST API(sub-task #5) for the JMX service(I am hoping to work on this based on the availability of the time).

 
**Background**

I am a graduate student in Computer Science in University of Toledo, OH, USA. I have over six years of programming including 5+ years of professional Java programming and 2+ years of professional C programming experience. Before come to graduate school I was a software engineer for 5 years in open source SOA company, WSO2 (http://wso2.com). There I contributed to various products in WSO2 SOA stack. I also developed one of the products from scratch as part of my work at WSO2 and acted as the release manager until its 1.0.0 release. I am a committer and PMC member in Apache software foundation for Apache Synapse (https://synapse.apache.org/) [1]. Recently I developed an AMQP transport [2] for Apache Synapse. Now it’s part of the official Apache Synapse distribution [3]. I have strong skills and experience in data structures and algorithms, Java, distributed systems, git, Maven and open source required for the successful completion of this project. I enjoy working on data structures and algorithms, high volume messaging systems and writing systems software.

* [1] - http://people.apache.org/committers-by-project.html#synapse-pmc 
* [2] - https://github.com/danrk/experimental/tree/master/java/org.apache.synapse.transport.amqp
* [3] - https://svn.apache.org/repos/asf/synapse/trunk/java/modules/transports/optional/amqp/

**Why do I want to contribute to Stratosphere community?**

I am new to Big Data space and I think Stratosphere is a very exciting Big Data project. I would like to take this opportunity to step into the Big Data space by contributing to Stratosphere and learn the technologies and tools in Big Data.

**Acknowledgement** 

I would like to thank the members of the Stratosphere community for the support given. Some discussion points can be found at https://groups.google.com/forum/#!topic/stratosphere-dev/sHq7xFIt07M. 

**References**

* http://docs.oracle.com/javase/7/docs/technotes/guides/management/overview.html
* https://github.com/stratosphere/stratosphere/issues/456
* http://www.zabbix.com/
* http://ganglia.sourceforge.net/
* http://docs.oracle.com/javase/7/docs/api/javax/management/MBeanServerConnection.html