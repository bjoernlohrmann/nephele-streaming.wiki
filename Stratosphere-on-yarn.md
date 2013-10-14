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

start Stratosphere JobManager

NM_HOST=localhost ./nephele-yarn-jm-launcher.sh
better
```
NM_HOST=localhost AM_CONTAINER_ID=container_0_0_0_0 NEPHELE_HOME=/home/robert/Projekte/ozone/ozone/stratosphere-dist/target/stratosphere-dist-0.4-ozone-SNAPSHOT-bin/stratosphere-0.4-ozone-SNAPSHOT/ ./nephele-yarn-jm-launcher.sh
```