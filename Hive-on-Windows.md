This page contains the steps for deploying HIVE to the Windows Hadoop Cluster.

# Setup environment variables
|Variables       |Value                 |
|----------------|----------------------|
|HIVE_HOME       |/d/data-analytics/hive|
|HADOOP_CLASSPATH|

Add `D:\data-analytics\hive\bin` to Path environment variable.

# Install Hive

## Download the Binaries
```console
PS D:\> cd d:\data-analytics\
PS D:\> wget https://archive.apache.org/dist/hive/hive-3.0.0/apache-hive-3.0.0-bin.tar.gz -OutFile apache-hive-3.0.0-bin.tar.gz
#PS D:\> wget http://apache.is.co.za/hive/hive-3.1.2/apache-hive-3.1.2-bin.tar.gz
```

## Install the Binaries
```console
$ cd /d/data-analytics/
$ tar -xvzf apache-hive-3.1.2-bin.tar.gz

$ echo "apache-hive-3.1.2" > apache-hive-3.1.2-bin/_version.txt
$ mv apache-hive-3.1.2-bin hive
```

# Setup Hive HDFS folders
```console
PS C:\> hdfs dfs -mkdir /tmp
PS C:\> hdfs dfs -mkdir -p /user/hive/warehouse

PS C:\> hdfs dfs -chmod g+w   /tmp
PS C:\> hdfs dfs -chmod g+w   /user/hive/warehouse
```

# Initialize metastore
Derby is used since the purpose of the environment is to be a temporary completely self-contained solution:
```console
schematool -dbType derby -initSchema
```


# Web References
- Apache Hive 3.0.0 Installation on Windows 10 Step by Step Guide - Installing and Running Hadoop and Spark on Windows - https://kontext.tech/docs/DataAndBusinessIntelligence/p/apache-hive-300-installation-on-windows-10-step-by-step-guide
