This page contains the steps for deploying HIVE to the Windows Hadoop Cluster.

# Install Cygwin
Install `https://cygwin.com/setup-x86_64.exe` with the default options. This will be required to run Hive as it must be executed from bash.

## Create a symbolic link
This is required since Java doesn’t understand Cygwin path properly.

```console
D:\>mkdir cygdrive
D:\>mklink /J  D:\cygdrive\d\ D:\
Junction created for D:\cygdrive\d\ <<===>> D:\
```

# Install Hive

# Setup environment variables
|Variables|Value                 |
|---------|----------------------|
|HIVE_HOME|d:\data-analytics\hive|

Add `D:\data-analytics\hive\bin` to Path environment variable.
## Download the Binaries
```console
PS D:\> cd d:\data-analytics\
PS D:\> wget http://apache.is.co.za/hive/hive-3.1.2/apache-hive-3.1.2-bin.tar.gz -OutFile apache-hive-3.1.2-bin.tar.gz
```

## Install the Binaries
```console
$ cd /d/data-analytics/
$ tar -xvzf apache-hive-3.1.2-bin.tar.gz

$ echo "hive-3.1.2" > apache-hive-3.1.2-bin/_version.txt
$ mv apache-hive-3.1.2-bin hive
```

## Edit hive-config.sh
Append the following to `hive/bin/hive-config.sh`

```shell
export HADOOP_HOME='/cygdrive/d/data-analytics/hadoop'
export PATH=$PATH:$HADOOP_HOME/bin
export HIVE_HOME='/cygdrive/d/data-analytics/hive'
export PATH=$PATH:$HIVE_HOME/bin
export HADOOP_CLASSPATH=$HADOOP_CLASSPATH:$HIVE_HOME/lib/*.jar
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
$ cd d:\data-analytics
$ schematool -dbType derby -initSchema
```


# Web References
- Apache Hive 3.0.0 Installation on Windows 10 Step by Step Guide - Installing and Running Hadoop and Spark on Windows - https://kontext.tech/docs/DataAndBusinessIntelligence/p/apache-hive-300-installation-on-windows-10-step-by-step-guide
- Setup Hive on Hadoop YARN Cluster - /bin/hive-config.sh
- https://stackoverflow.com/questions/52719538/failed-to-initialize-schema-for-hiveserver2-in-apache-hive-3-0-0-on-cygwin-wind
