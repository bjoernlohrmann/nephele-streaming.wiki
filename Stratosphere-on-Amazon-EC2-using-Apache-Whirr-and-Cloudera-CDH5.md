#  Run Stratosphere with YARN on Amazon EC2 using Apache Whirr using Cloudera CDH5

This might end in a blog post.

## Install Apache Whirr

```bash
curl -O http://www.apache.org/dist/whirr/whirr-0.8.2/whirr-0.8.2.tar.gz
tar zxf whirr-0.8.2.tar.gz; cd whirr-0.8.2 

ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa_whirr 
```

## Prepare a cluster definition

Create a `cdh-yarn.properties` file:
```
whirr.cluster-name=myhadoopcluster
whirr.instance-templates=1 hadoop-namenode+yarn-resourcemanager+mapreduce-historyserver,2 hadoop-datanode+yarn-nodemanager
whirr.provider=aws-ec2
whirr.identity=<cloud-provider-identity>
whirr.credential=<cloud-provider-credential>
whirr.private-key-file=${sys:user.home}/.ssh/id_rsa_whirr
whirr.public-key-file=${sys:user.home}/.ssh/id_rsa_whirr.pub
whirr.env.mapreduce_version=2
whirr.env.repo=cdh5
whirr.hadoop.install-function=install_cdh_hadoop
whirr.hadoop.configure-function=configure_cdh_hadoop
whirr.mr_jobhistory.start-function=start_cdh_mr_jobhistory
whirr.yarn.configure-function=configure_cdh_yarn
whirr.yarn.start-function=start_cdh_yarn
whirr.hardware-id=m1.large
whirr.image-id=us-east-1/ami-ccb35ea5
whirr.location-id=us-east-1
```

## Start the cluster
```bash
bin/whirr launch-cluster --config cdh-yarn.properties --private-key-file ~/.ssh/id_rsa_whirr 
```

The output will look like this:
```
Running on provider aws-ec2 using identity XXXXX
Bootstrapping cluster
Configuring template for bootstrap-hadoop-namenode_yarn-resourcemanager_mapreduce-historyserver
Configuring template for bootstrap-hadoop-datanode_yarn-nodemanager
Starting 1 node(s) with roles [hadoop-namenode, yarn-resourcemanager, mapreduce-historyserver]
Starting 2 node(s) with roles [hadoop-datanode, yarn-nodemanager]
```
... Wait for 5 minutes ...



Start a SOCKS proxy on localhost:6666
```bash
 . ~/.whirr/myhadoopcluster/hadoop-proxy.sh
```

## Shut down the cluster
```bash
bin/whirr destroy-cluster --config recipes/zookeeper.properties --private-key-file ~/.ssh/id_rsa_whirr
```

Used material:
http://www.cloudera.com/content/cloudera-content/cloudera-docs/CDH5/latest/CDH5-Installation-Guide/cdh5ig_topic_22_5.html
http://archive.cloudera.com/cdh5/cdh/5/whirr/whirr-in-5-minutes.html

Note: Whirr does not run with the latest version of java (I also used 1.7.0_51): https://cloudifysource.zendesk.com/entries/38520133-EC2-bootstrap-problem-