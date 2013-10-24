(This is still work in progress. The current code is in https://github.com/rmetzger/ozone/tree/gith_tobias_yarn)

This is a little tutorial on how to run Stratosphere with Hadoop Yarn.

Build Stratosphere with Yarn support:
```
mvn -Dhadoop.profile=2 clean package -DskipTests
```

Download hadoop 2.0.5-beta. 
Follow this manual: http://hadoop.apache.org/docs/r2.0.6-alpha/hadoop-project-dist/hadoop-common/SingleCluster.html

start yarn 
```
./yarn-daemon.sh start resourcemanager
./yarn-daemon.sh start nodemanager
```


To start the job, run the following code `YarnTestJob` in nephele-common-yarn.
