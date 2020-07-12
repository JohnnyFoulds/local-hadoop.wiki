Currently I have 3 Microsoft Windows Server 2016 servers provisioned and have an urgent need to do some data crunching. Ideally I should have had Linux machines instead with the same specs but corporate red-tape makes the process of getting new servers provisioned a lengthy process so this is an attempt to make best use of the resources I already have.

# Available Servers
|Server Name  |IP         |CPU|Memory|Data Drive|
|-------------|-----------|---|------|----------|
|ASHP111ZATCWI|10.121.5.191| 4 | 16 GB|   249 GB |
|ASHP112ZATCWI|10.121.5.201| 4 | 16 GB|   249 GB |
|ASHP113ZATCWI|10.121.5.151| 4 | 16 GB|   249 GB |

# Pre-Installed Software
- Notepad++ - https://notepad-plus-plus.org/download/v7.7.1.html
- Git for Windows - https://git-scm.com/download/win
- Java 8 - https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

# Install Hadoop Binaries
1. Create the directory where Hadoop will be installed to.
```console
$ cd /d
$ mkdir data-analytics
```

2. Download the latest binary (3.1.2) from http://hadoop.apache.org/releases.html
```console
$ cp /c/Temp/hadoop-3.1.2.tar.gz /d/data-analytics/
$ cd /d/data-analytics/
```

3. Extract the installation files
``` console
$ tar -xvzf hadoop-3.1.2.tar.gz
```

# Patch Hadoop
1. Download - https://github.com/s911415/apache-hadoop-3.1.0-winutils/raw/master/bin/winutils.exe
2. Download - https://github.com/s911415/apache-hadoop-3.1.0-winutils/raw/master/bin/hadoop.dll
2. Copy to the `bin` directory.
```console
$ cp /c/Temp/winutils.exe /d/data-analytics/hadoop-3.1.2/bin/
$ cp /c/Temp/hadoop.dll /d/data-analytics/hadoop-3.1.2/bin/
```

# Setup environment variables
The following environment variables need to be configured:
- JAVA_HOME: pointing to the Java JDK installation folder. It is important to not use spaces in the path, use for example `C:\PROGRA~1\Java\jdk1.8.0_221`
- HADOOP_HOME: pointing to Hadoop folder.

[[images/environment-variables.png]]

Add `%JAVA_HOME%\bin`, `%HADOOP_HOME%\bin`, and `%HADOOP_HOME%\sbin` into Path environment variable.

[[images/environment-path.png]]

If you are using hadoop-3.1.1:
```console
PS C:\> cp $env:HADOOP_HOME\share\hadoop\yarn\timelineservice\hadoop-yarn-server-timelineservice-* $env:HADOOP_HOME\share\hadoop\yarn\
```

# Verify the Setup
```console
PS C:\> hadoop -version
java version "1.8.0_221"
Java(TM) SE Runtime Environment (build 1.8.0_221-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.221-b11, mixed mode)
```

## Test MapReduce
```console
PS C:\> d:
PS D:\> cd data-analytics\hadoop-3.1.2
PS D:\data-analytics\hadoop-3.1.2> mkdir input
PS D:\data-analytics\hadoop-3.1.2> cp etc/hadoop/* input

PS D:\data-analytics\hadoop-3.1.2> rm .\input\*.d
PS D:\data-analytics\hadoop-3.1.2> hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-3.1.2.jar grep input output 'dfs[a-z.]+'

PS D:\data-analytics\hadoop-3.1.2> cat .\output\*
5       dfs.audit.logger
3       dfs.server.namenode.
3       dfs.logger
2       dfs.sh
2       dfs.audit.log.maxfilesize
2       dfs.audit.log.maxbackupindex
1       dfsadmin
1       dfs.namenode.servicerpc
1       dfs.namenode.rpc
1       dfs.namenode.ec.policies.max.cellsize
1       dfs.log
```
# Pseudo-distributed Mode
The steps below describes running Hadoop in Pseudo-distributed Mode on `PSHP111ZATCWI` as a POC to test the environment before moving on to the remaining nodes in the cluster.

```console
PS C:\> mkdir D:\data-analytics\hadoop-3.1.2\namenode
PS C:\> mkdir D:\data-analytics\hadoop-3.1.2\datanode
```

## Configuration Files
The files below are located in `D:\data-analytics\hadoop-3.1.2\etc\hadoop`.

### core-site.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>

<configuration>
	<property>
		<name>fs.defaultFS</name>
		<value>hdfs://localhost:9000</value>
	</property>
</configuration>
```

### mapred-site.xml
```xml
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>

<configuration>
	<property>
		<name>mapreduce.framework.name</name>
		<value>yarn</value>
	</property>
</configuration>
```

### hdfs-site.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>

<configuration>
	<property>
		<name>dfs.replication</name>
		<value>1</value>
	</property>
	<property>
		<name>dfs.namenode.name.dir</name>
		<value>file:///D:/data-analytics/hadoop-3.1.2/namenode</value>
	</property>
	<property>
		<name>dfs.datanode.data.dir</name>
		<value>file:///D:/data-analytics/hadoop-3.1.2/datanode</value>
	</property>
</configuration>
```

### yarn-site.xml
```xml
<?xml version="1.0"?>

<configuration>
	<property>
		<name>yarn.nodemanager.aux-services</name>
		<value>mapreduce_shuffle</value>
	</property>
	<property>
		<name>yarn.nodemanager.auxservices.mapreduce.shuffle.class</name>  
		<value>org.apache.hadoop.mapred.ShuffleHandler</value>
	</property>
</configuration>
```

## Boot HDFS
```console
PS C:\> hdfs namenode -format
PS C:\> start-dfs.cmd
PS C:\> start-yarn.cmd
```

Navigate to the following URLs to confirm that everything is running:
- http://localhost:8088 - Hadoop All Applications
- http://localhost:9870 - Name Node Information

Test HDFS with the following commands:
```console
PS C:\> hdfs dfs -mkdir /users
PS C:\> hdfs dfs -mkdir /users/johnny

PS C:\> jps
6720 ResourceManager
5508 NameNode
6532 DataNode
7332 NodeManager
9064 Jps
```

## Running a Hadoop Job
```console
PS C:\> hdfs dfs -mkdir /input
PS C:\> hdfs dfs -put D:\data-analytics\hadoop-3.1.2\input\* /input
PS C:\> hdfs dfs -ls /input

PS C:\> hadoop jar $env:HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.1.2.jar grep /input /output 'dfs[a-z.]+'
PS C:\> hdfs dfs -cat /output/*
5       dfs.audit.logger
3       dfs.server.namenode.
3       dfs.logger
2       dfs.sh
2       dfs.audit.log.maxfilesize
2       dfs.audit.log.maxbackupindex
1       dfsadmin
1       dfs.namenode.servicerpc
1       dfs.namenode.rpc
1       dfs.namenode.ec.policies.max.cellsize
1       dfs.log
```

Have a look on http://pshp111zatcwi:8088/cluster to see the execution.

# Configuring the Cluster
1. Shutdown Hadoop: `PS C:\> stop-all.cmd`
2. Format the hdfs file system: `PS C:\> hdfs namenode -format`
3. Create a tar file to move to the other nodes: `$ tar -zcvf data-analytics.tar.gz /d/data-analytics`
4. Extract the archive on the nodes: `$ tar -xvzf /c/temp/data-analytics.tar.gz --directory /d`, `$ mv /d/d/data-analytics/ /d/data-analytics/`.
5. Ensure that the `Pre-Installed Software` are deployed to the two worker nodes, and that the `Environment Variables` has been configured.
6. In `core-site.xml` use `hdfs://pshp111zatcwi:9000` instead of `localhost`.
7. In `yarn-site.xml` add the following popery:
```xml
	<property>
		<name>yarn.resourcemanager.hostname</name>
		<value>pshp111zatcwi</value>
	</property>
```
8. Edit the `works` file and add the cluster nodes.
```
pshp112zatcwi
pshp113zatcwi
```

## PSHP111ZATCWI
```shell
PS C:\> rm D:\data-analytics\hadoop-3.1.2\datanode\*
PS C:\> hdfs namenode -format
PS C:\> start-yarn.cmd
PS C:\> start-dfs.cmd
PS C:\> jps
4416 Jps
6752 NameNode
11560 DataNode
9276 NodeManager
9484 ResourceManager
```

## PSHP112ZATCWI & PSHP113ZATCWI
```
PS C:\> rm D:\data-analytics\hadoop-3.1.2\datanode\*
PS C:\> start-yarn.cmd
PS C:\> start-dfs.cmd
```

# Web References
- Install Hadoop 3.0.0 in Windows (Single Node) - https://kontext.tech/docs/DataAndBusinessIntelligence/p/install-hadoop-300-in-windows-single-node?year=2018&month=2&day=25
- Hadoop Cluster Setup - https://hadoop.apache.org/docs/r3.0.3/hadoop-project-dist/hadoop-common/ClusterSetup.html
- How to Install and Set Up a 3-Node Hadoop Cluster - https://www.linode.com/docs/databases/hadoop/how-to-install-and-set-up-hadoop-cluster/
- Installing Hadoop 3.1.0 multi-node cluster on Ubuntu 16.04 Step by Step - https://towardsdatascience.com/installing-hadoop-3-1-0-multi-node-cluster-on-ubuntu-16-04-step-by-step-8d1954b31505
- Setup a 3-node Hadoop-Spark-Hive cluster from scratch using Docker - https://medium.com/@aditya.pal/setup-a-3-node-hadoop-spark-hive-cluster-from-scratch-using-docker-332dae6b98d0
- How to Install Hadoop on Windows - https://exitcondition.com/install-hadoop-windows/
- https://dev.to/awwsmm/installing-and-running-hadoop-and-spark-on-windows-33kc
- Apache Hive 3.0.0 Installation on Windows 10 Step by Step Guide - Installing and Running Hadoop and Spark on Windows - https://kontext.tech/docs/DataAndBusinessIntelligence/p/apache-hive-300-installation-on-windows-10-step-by-step-guide
- Install Zeppelin 0.7.3 in Windows - https://kontext.tech/docs/DataAndBusinessIntelligence/p/install-zeppelin-073-in-windows
- WindowsProblems - https://cwiki.apache.org/confluence/display/HADOOP2/WindowsProblems
- Spark 2.3 java.lang.NoSuchMethodError - https://stackoverflow.com/questions/50388919/spark-2-3-java-lang-nosuchmethoderror-io-netty-buffer-pooledbytebufallocator-me

# Courses
- The Building Blocks of Hadoop - HDFS, MapReduce, and YARN - https://app.pluralsight.com/library/courses/building-blocks-hadoop-hdfs-mapreduce-yarn/
