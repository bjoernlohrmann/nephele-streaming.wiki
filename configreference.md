# Configuration Reference

This page contains a reference for all the configuration settings used in the Stratosphere system. Options in the files *nephele-user.xml* and *pact-user.xml* are treated equally; the configuration options are only spread across two files to structure the configuration.

## Most Common Options

This section lists the most common options that are configured.

### Most Common Nephele Options

 | Key                                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Default Value        | 
 | ---                                 | -----------                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | -------------        | 
 | *jobmanager.rpc.address*          | The IP address of the JobManager.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | *"127.0.0.1"*      | 
 | *jobmanager.rpc.port*             | The port number of the JobManager.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | *6123*             | 
 | *jobmanager.profiling.enable*     | The key to check if the job manager's profiling component should be enabled (required for load charts in NepheleGUI).                                                                                                                                                                                                                                                                                                                                                                                                                           | *"false"*          | 
 | *taskmanager.tmp.dirs*            | The directory for temporary files, or a list of directories separated by the systems directory delimiter (for example ':' (colon) on Linux/Unix). If multiple directories are specified then the temporary files will be distributed across the directories in a round robin fashion. The I/O manager component will spawn one reading and one writing thread per directory. A directory may be listed multiple times to have the I/O manager use multiple threads for it (for example if it is physically stored on a very fast disc or RAID). | The system's tmp dir | 
 | *taskmanager.memory.size*         | The amount of memory available for the task manager's memory manager, in megabytes. The memory manager distributes memory among the different tasks, which need it for sorting, hash tables, or result caching. If unspecified (-1), the memory manager will take a fixed ratio of the heap memory available to the JVM after all Nephele services have started (0.8).                                                                                                                                                                          | *-1*               | 
 | *channel.network.numberOfBuffers* | The default number of buffers available to the system. This number determines how many channels a TaskManager can have at the same time and how well buffered the channels are. If a job is rejected or you get a warning that the system has too little buffers available, increase this value.                                                                                                                                                                                                                                                | *256*              | 


### Most Common PACT Options

 | Key                                            | Description                                                                                                                                                                                                                                                                                                                                        | Default Value | 
 | ---                                            | -----------                                                                                                                                                                                                                                                                                                                                        | ------------- | 
 | *pact.parallelization.degree*                | The default degree of parallelism to use for pact programs that have no degree of parallelism specified. A value of -1 indicates no limit, in which the degree of parallelism is set to the number of available instances (at the time of compilation) times the intra-node parallelism of each instance.                                          | *-1*        | 
 | *pact.parallelization.max-intra-node-degree* | The maximal number of parallel instances of the user function that are assigned to a single computing instance. A value of -1 indicates no limit. If the desired degree of parallelism is not achievable with the given number of instances and the given upper limit per instance, then the degree of parallelism may be reduced by the compiler. | *-1*        | 


----

The following sections give a conclusive overview of all configuration parameters.

## PACT

### Pact Compiler

The following parameters configure the PACT compiler and have therefore an impact on the scheduling and execution of PACT programs on Nephele.

 | Key                                            | Description                                                                                                                                                                                                                                                                                                                                                                                       | Default Value | 
 | ---                                            | -----------                                                                                                                                                                                                                                                                                                                                                                                       | ------------- | 
 | *pact.parallelization.degree*                | The default degree of parallelism to use for pact programs that have no degree of parallelism specified. A value of -1 indicates no limit, in which the degree of parallelism is set to the number of available instances at the time of compilation.                                                                                                                                             | *-1*        | 
 | *pact.parallelization.max-intra-node-degree* | The maximal number of parallel instances of the user function that are assigned to a single computing instance. A value of -1 indicates no limit. If the desired degree of parallelism is not achievable with the given number of instances and the given upper limit per instance, then the degree of parallelism may be reduced by the compiler.                                                | *1*         | 
 | *pact.parallelization.maxmachines*           | An optional hard limit in the number of machines (Nephele Instances) to use. A program will never use more than the here specified number of machines. If set to '-1', the limit is set by the maximal number of instances available in the cluster. If this value is set, the actual number of machines used for certain tasks may be even lower than this value, due to scheduling constraints. | *-1*        | 


### Web Frontend

These parameters configure the PACT web interface. For information on how to start, use, and configure the PACT web interface, refer to [here](wiki/executepactprogram).

 | *pact.web.port*      | The port of the frontend web server                                                                     | *8080*                    | 
 | -----------------      | -----------------------------------                                                                     | --------                    | 
 | *pact.web.rootpath*  | The path to the root directory containing the web documents                                             | *"./resources/web-docs/"* | 
 | *pact.web.temp*      | The temp directory for the web server. Used for example for caching file fragments during file-uploads. | *"/tmp"*                  | 
 | *pact.web.uploaddir* | The directory into which the web server will store uploaded pact programs.                              | *"/tmp/pact-jobs/"*       | 
 | *pact.web.plandump*  | The directory into which the web server will dump temporary JSON files describing pact plans.           | *"/tmp/pact-plans/"*      | 


----


## Nephele

### nephele-common

These parameters are relevant for configuration of Nephele channels. 

 | Key                              | Description                                                                         | Default Value | 
 | ---                              | -----------                                                                         | ------------- | 
 | *channel.file.compressor*      | The name of the Compressor class used by the output channel whose type is FILE.     | *null*      | 
 | *channel.network.compressor*   | The name of the Compressor class used by the output channel whose type is NETWORK.  | *null*      | 
 | *channel.file.decompressor*    | The name of the Decompressor class used by the input channel whose type is FILE.    | *null*      | 
 | *channel.network.decompressor* | The name of the Decompressor class used by the input channel whose type is NETWORK. | *null*      | 

 | *channel.compression.lightClass*   | Library class for compression level light.   | *null* | 
 | ----------------------------------   | ------------------------------------------   | -------- | 
 | *channel.compression.mediumClass*  | Library class for compression level medium.  | *null* | 
 | *channel.compression.heavyClass*   | Library class for compression level heavy.   | *null* | 
 | *channel.compression.dynamicClass* | Library class for dynamic compression level. | *null* | 



### nephele-ec2cloudmanager

These parameters are relevant if you want to setup Nephele in a Cloud environment. See [Cloud Setup](wiki/cloudsetup) for information how to setup Nephele in Cloud mode.

 | Key                                         | Description                                                                                                                                                                                                                                                                                                              | Default Value             | 
 | ---                                         | -----------                                                                                                                                                                                                                                                                                                              | -------------             | 
 | *instancemanager.ec2.leaseperiod*         | The lease period of cloud instances (in ms). The cloud manager tries to keep unused, but already launched, instances running as backup until the next full lease period is reached (many IaaS providers use a lease period of 1 hour)                                                                                    | 1 hour                    | 
 | *instancemanager.ec2.cleanupinterval*     | The interval of cleaning up of a CloudInstance. If the CloudManager does not receive the heartbeat from the CloudInstance for more than the interval, the CloudManager will regard it as dead. The interval is measured in milliseconds. The valid interval should be a multiple of 10 seconds, otherwise it is invalid. | *2 * 60 * 1000 (2 min)* | 
 | *instancemanager.ec2.availabilityzone*    | The preferred EC2 availability zone                                                                                                                                                                                                                                                                                      | *null*                  | 
 | *instancemanager.ec2.defaultawsaccessid*  | The Amazon EC2 AWS Access ID (this can also be set on a per-job basis). If a job-specific access ID is provided, it is preferred over the global value. Access ID and secret key are needed in order to allocate worker instances.                                                                                       | *null*                  | 
 | *instancemanager.ec2.defaultawssecretkey* | The corresponding EC2 secret key                                                                                                                                                                                                                                                                                         | *null*                  | 
 | *instancemanager.ec2.endpoint*            | The webservice endpoint (default: ec2.eu-west-1.amazonaws.com)                                                                                                                                                                                                                                                           | *AWS EU*                | 
 | *instancemanager.ec2.defaultami*          | The (AMI) image ID of the image to be started for the worker nodes. Note: in case of AWS, this ID is region-specific. This can also be set job-specific.                                                                                                                                                                 | *null*                  | 
 | *instancemanager.ec2.type.i*              | The instance type for instance number *i*.                                                                                                                                                                                                                                                                             | *null*                  | 
 | *instancemanager.ec2.defaulttype*         | The default instance type.                                                                                                                                                                                                                                                                                               | *null*                  | 
 |                                             |                                                                                                                                                                                                                                                                                                                          |                           | 












 
### nephele-ec2cloudmanager (job-specific parameters)

these parameters must be supplied using job-specific configurations.
 | *job.ec2.awsaccessid*  | The access key for AWS (mandatory if no global key is set). If job-specific id/key is present it will be preferred over the global configuration. | *null* | 
 | -----------------------  | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | 
 | *job.ec2.awssecretkey* | The correspondign secret key for AWS (mandatory if no global key is set)                                                                          | *null* | 
 | *job.ec2.sshkeypair*   | Name of the AWS SSH keypair to access worker instances (this optional)                                                                            | *null* | 
 | *job.ec2.ami*          | Job-specific image ID of the image to be used (will be preferred over global conf))                                                               | *null* | 



### nephele-clustermanager

The following parameters configure Nephele's [ClusterManager](wiki/clustermanager) and the types of instances managed by it.

 | Key                                                  | Description                                                                                                                                                                                                                                                                                                                                                                 | Default Value      | 
 | ---                                                  | -----------                                                                                                                                                                                                                                                                                                                                                                 | -------------      | 
 | *instancemanager.cluster.cleanupinterval*          | The cleanup interval (in seconds). Instances that do not report via a heartbeat within the interval to the ClusterManager are removed.                                                                                                                                                                                                                                      | *2 * 60 (2 min)* | 
 | *instancemanager.cluster.defaulttype*              | The index of the default instance type.                                                                                                                                                                                                                                                                                                                                     | *1*              | 
 | *config.dir*                                       | The config directory dir.                                                                                                                                                                                                                                                                                                                                                   | *null*           | 
 | *instancemanager.cluster.type.n* , with n: int > 0 | n is an id for an instance type.     Instance types are defined as "instanceName,numComputeUnits,numCores,memorySize,diskCapacity,pricePerHour".     "m1.small,2,1,2048,10,10" describes an instance type named "m1.small" with 2 computational units, 1 CPU core, 2048 MB main memory and 10 GB disk capacity. It is charged 10 for running an instance of this type per hour. | *null*           | 



### nephele-hdfs

These parameters configure the default HDFS used by Nephele.

 | Key                     | Description                                                              | Default Value | 
 | ---                     | -----------                                                              | ------------- | 
 | *fs.hdfs.hdfsdefault* | The absolute path of Hadoop's own configuration file "hdfs-default.xml". | *null*      | 
 | *fs.hdfs.hdfssite*    | The absolute path of Hadoop's own configuration file "hdfs-site.xml".    | *null*      | 


### nephele-profiling

These parameters configure Nephele's profiling features.

 | Key                                      | Description                                                                                     | Default Value | 
 | ---                                      | -----------                                                                                     | ------------- | 
 | *jobmanager.profiling.enable*          | Enables/disables the job manager's profiling component.                                         | *"false"*   | 
 | *jobmanager.profiling.classname*       | The class name of the the job manager's profiling component to load if profiling is enabled.    | *null*      | 
 | *taskmanager.profiling.classname*      | The class name of the task manager's profiling component to load if profiling is enabled.       | *null*      | 
 | *taskmanager.profiling.rpc.numhandler* | Number of threads for the profiler.                                                             | *3*         | 
 | *taskmanager.profiling.reportinterval* | The interval in which a task manager is supposed to send profiling data to the job manager (s). | *2*         | 
 | *jobmanager.profiling.rpc.port*        | The job manager's profiling RPC port.                                                           | *6124*      | 


### nephele-server

The following parameters configure Nephele's JobManager, TaskManager, and runtime channel management.

 | Key                                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Default Value                    | 
 | ---                                                   | -----------                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | -------------                    | 
 | *discoveryservice.magicnumber*                      | The discovery service's magic number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | *0*                            | 
 | *discoveryservice.port*                             | The port which the discovery service runs on.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | *7001*                         | 
 | *job.execution.retries*                             | The default number of times of vertex shall be reexecuted before its execution is considered as failed.                                                                                                                                                                                                                                                                                                                                                                                                                                         | *2*                            | 
 | *jobclient.polling.interval*                        | The recommended client polling interval (seconds).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | *5*                            | 
 | *jobmanager.rpc.address*                            | The IP address of the JobManager.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | *"127.0.0.1"*                  | 
 | *jobmanager.rpc.port*                               | The port number of the JobManager.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | *6123*                         | 
 | *jobmanager.rpc.numhandler*                         | The number of RPC threads for the JobManager.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | *3*                            | 
 | *jobmanager.profiling.enable*                       | Decide whether the Profiler is used or not.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | *false*                        | 
 | *taskmanager.rpc.port*                              | The task manager's IPC port.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | *6122*                         | 
 | *taskmanager.data.port*                             | The task manager's data port used for NETWORK channels.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | *6121*                         | 
 | *taskmanager.setup.usediscovery*                    | !Enables/Disables discovery service for the TaskManager. If enabled, the TaskManager will use discovery service to find the JobManager in the network.                                                                                                                                                                                                                                                                                                                                                                                          | *true*                         | 
 | *taskmanager.setup.periodictaskinterval*            | The interval of periodic tasks (Heartbeat, check Task Execution) by the TaskManager. The interval is measured in milliseconds.                                                                                                                                                                                                                                                                                                                                                                                                                  | *1000*                         | 
 | *taskmanager.memory.size*                           | The amount of memory available for the task manager's memory manager, in megabytes. The memory manager distributes memory among the different tasks, which need it for sorting, hash tables, or result caching. If unspecified (-1), the memory manager will take a fixed ratio of the heap memory available to the JVM after all Nephele services have started (0.8).                                                                                                                                                                          | *-1*                           | 
 | *taskmanager.tmp.dirs*                              | The directory for temporary files, or a list of directories separated by the systems directory delimiter (for example ':' (colon) on Linux/Unix). If multiple directories are specified then the temporary files will be distributed across the directories in a round robin fashion. The I/O manager component will spawn one reading and one writing thread per directory. A directory may be listed multiple times to have the I/O manager use multiple threads for it (for example if it is physically stored on a very fast disc or RAID). | ''The system's tmp dir''         | 
 | *channel.network.numberOfBuffers*                   | The default number of buffers available to the system. This number determines how many channels a TaskManager can have at the same time and how well buffered the channels are. If a job is rejected or you get a warning that the system has too little buffers available, increase this value.                                                                                                                                                                                                                                                | *256*                          | 
 | *channel.network.bufferSizeInBytes*                 | The default number of read buffers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | *64 * 1024 (64 k)*             | 
 | *channel.network.numberOfOutgoingConnectionThreads* | The default number of outgoing connection threads.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | *1*                            | 
 | *channel.network.numberOfConnectionRetries*         | The default number of connection retries.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | *10*                           | 
 | *channel.network.allowSenderSideSpilling*           | !Enables/Disables spilling of network channels.      Spilling happens if a task does not consume data as fast as it arrives on the network.      Spilling can prevent deadlocks but can cause bad performance.                                                                                                                                                                                                                                                                                                                                      | *false*                        | 
 | *channel.network.mergeSpilledBuffers*               | Enables/disables merging of spilled buffers                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | *true*                         | 
 | *channel.inMemory.numberOfConnectionRetries*        | The number of connection retries.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | *30*                           | 
 | *checkpoint.local.path*                             | Path in the local filesystem used for checkpointing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | *temp dir detected by the JVM* | 
 | *checkpoint.distributed.path*                       | Path in a distributed FS used for distributed checkpointing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | *null*                         | 
 | *checkpoint.mode*                                   | Checkpointing strategy to be used (always,network,never)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | *never*                        | 











### nephele-visualization

These parameters configure Nephele's visualization client.

