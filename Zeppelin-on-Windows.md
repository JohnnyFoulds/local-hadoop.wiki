# Install Spark Binaries
1. Download the binaries from: https://www.apache.org/dyn/closer.lua/spark/spark-2.4.3/spark-2.4.3-bin-hadoop2.7.tgz
2. Extract the files in the `/d/data-analytics` directory: `$ tar -xvf /c/temp/spark-2.4.3-bin-hadoop2.7.tgz`

# Setup environment variables
Add the following environment variables:

|Variables      |Value                                      |
|---------------|-------------------------------------------|
|SPARK_HOME     |D:\data-analytics\spark-2.4.3-bin-hadoop2.7|
|HADOOP_CONF_DIR|%HADOOP_HOME%\etc\hadoop                   |
|LD_LIBRARY_PATH|%HADOOP_HOME%\lib\native                   |

Add `%SPARK_HOME%\bin` to Path environment variable.

If you are using hadoop-3.1.0 & spark-2.3.2-bin-hadoop2.7:
``` console
PS C:\> mv $env:HADOOP_HOME\share\hadoop\hdfs\lib\netty-all-4.0.52.Final.jar $env:HADOOP_HOME\share\hadoop\hdfs\lib\netty-all-4.0.52.Final.jar.old
PS C:\> cp $env:SPARK_HOME\jars\netty-all-4.1.17.Final.jar $env:HADOOP_HOME\share\hadoop\hdfs\lib\
```

# Configure Spark
```shell
$ cp $SPARK_HOME/conf/spark-defaults.conf.template $SPARK_HOME/conf/spark-defaults.conf
$ nano $SPARK_HOME/conf/spark-defaults.conf
```

Use the following settings:
```
spark.master						yarn
spark.driver.memory					512m
spark.yarn.am.memory				512m
spark.executor.memory				512m
spark.eventLog.enabled				true
spark.eventLog.dir					hdfs://pshp111zatcwi:9000/spark-logs
spark.history.provider				org.apache.spark.deploy.history.FsHistoryProvider
spark.history.fs.logDirectory		hdfs://pshp111zatcwi:9000/spark-logs
spark.history.fs.update.interval	10s
spark.history.ui.port				18080
spark.yarn.archive					hdfs://pshp111zatcwi:9000/spark
```

Create the log directory in HDFS:
```shell
PS C:\> hdfs dfs -mkdir /spark-logs
```

# Configure YARN 
On all the nodes add the following properties to Hadoop `yarn-site.xml` file.
```xml
<property>
	<name>yarn.scheduler.maximum-allocation-mb</name>
	<value>14336</value>
</property>
<property>
	<name>yarn.nodemanager.pmem-check-enabled</name>
	<value>false</value>
</property>
<property>
	<name>yarn.nodemanager.vmem-check-enabled</name>
	<value>false</value>
</property>
```

Restart all the nodes to apply the new setting:
```shell
PS C:\> stop-yarn
stopping yarn daemons
SUCCESS: Sent termination signal to the process with PID 10580.
SUCCESS: Sent termination signal to the process with PID 1020.

INFO: No tasks running with the specified criteria.
PS C:\> stop-dfs
SUCCESS: Sent termination signal to the process with PID 11992.
SUCCESS: Sent termination signal to the process with PID 10524.
```

```shell
PS C:\> start-yarn
starting yarn daemons
PS C:\> start-dfs
```

# Getting Zip in Git Bash
1. Install https://github.com/bmatzelle/gow/wiki
2. copy `C:\Program Files (x86)\Gow\bin\zip.exe & zip32z64.dll` to `C:\Program Files\Git\mingw64\bin`

# Configure Spark JAR Location
```shell
$ cd $SPARK_HOME/jars/
$ zip $SPARK_HOME/spark-jars.zip ./*
```

```shell
PS C:\> hdfs dfs -mkdir /spark
PS C:\> hdfs dfs -put %SPARK_HOME%\spark-jars.zip /spark
```
 
# Submit a Spark Application
```shell
PS C:\> spark-submit --deploy-mode cluster --class org.apache.spark.examples.SparkPi %SPARK_HOME%/examples/jars/spark-examples_2.11-2.4.3.jar 10
```
 
#Web References
- Install, Configure, and Run Spark on Top of a Hadoop YARN Cluster - https://www.linode.com/docs/databases/hadoop/install-configure-run-spark-on-top-of-hadoop-yarn-cluster/
- Install Spark 2.2.1 in Windows - https://kontext.tech/docs/DataAndBusinessIntelligence/p/install-spark-221-in-windows
- Apache Zeppelin on Spark Cluster Mode - https://zeppelin.apache.org/docs/0.7.0/install/spark_cluster_mode.html
- Running Spark on YARN - https://spark.apache.org/docs/latest/running-on-yarn.html
- Gow - The lightweight alternative to Cygwin  - https://github.com/bmatzelle/gow/wiki