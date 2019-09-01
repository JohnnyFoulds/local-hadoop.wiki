Currently I have 3 Microsoft Windows Server 2016 servers provisioned and have an urgent need to do some heavy data crunching. Ideally I should have had Linux machines instead with the same specs but corporate red-tape makes the process of getting new servers provisioned a lengthy process so this is an attempt to make best use of the resources I already have.

# Available Servers
|Server Name  |IP         |CPU|Memory|Data Drive|
|-------------|-----------|---|------|----------|
|PSHP111ZATCWI|10.121.5.19| 4 | 16 GB|   249 GB |
|PSHP112ZATCWI|10.121.5.20| 4 | 16 GB|   249 GB |
|PSHP113ZATCWI|10.121.5.15| 4 | 16 GB|   249 GB |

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
```
tar -xvzf hadoop-3.1.2.tar.gz
```

# Setup environment variables
The following environment variables need to be configured:
- JAVA_HOME: pointing to the Java JDK installation folder.
- HADOOP_HOME: pointing to Hadoop folder.

[[images/environment-variables.png]]

Add `%JAVA_HOME%\bin` and `%HADOOP_HOME%\bin` into Path environment variable.

[[images/environment-variables.png]]

# Stand Alone - Initial Test
The steps below describes running Hadoop in stand alone mode on `PSHP111ZATCWI` as a POC to test the environment. The code was executed with **Git Bash**.


## Test MapReduce
```
$ cd /d/data-analytics/hadoop-3.1.2
$ mkdir input
$ cp -r etc/hadoop/* input/

$ bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-3.1.2.jar grep input output 'dfs[a-z.]+'

```

# Web References
- Install Hadoop 3.0.0 in Windows (Single Node) - https://kontext.tech/docs/DataAndBusinessIntelligence/p/install-hadoop-300-in-windows-single-node?year=2018&month=2&day=25
- Hadoop Cluster Setup - https://hadoop.apache.org/docs/r3.0.3/hadoop-project-dist/hadoop-common/ClusterSetup.html
- How to Install and Set Up a 3-Node Hadoop Cluster - https://www.linode.com/docs/databases/hadoop/how-to-install-and-set-up-hadoop-cluster/
- Installing Hadoop 3.1.0 multi-node cluster on Ubuntu 16.04 Step by Step - https://towardsdatascience.com/installing-hadoop-3-1-0-multi-node-cluster-on-ubuntu-16-04-step-by-step-8d1954b31505
- Setup a 3-node Hadoop-Spark-Hive cluster from scratch using Docker - https://medium.com/@aditya.pal/setup-a-3-node-hadoop-spark-hive-cluster-from-scratch-using-docker-332dae6b98d0
- How to Install Hadoop on Windows - https://exitcondition.com/install-hadoop-windows/
- Apache Hive 3.0.0 Installation on Windows 10 Step by Step Guide - https://kontext.tech/docs/DataAndBusinessIntelligence/p/apache-hive-300-installation-on-windows-10-step-by-step-guide
- Install Zeppelin 0.7.3 in Windows - https://kontext.tech/docs/DataAndBusinessIntelligence/p/install-zeppelin-073-in-windows

# Courses
- The Building Blocks of Hadoop - HDFS, MapReduce, and YARN - https://app.pluralsight.com/library/courses/building-blocks-hadoop-hdfs-mapreduce-yarn/
