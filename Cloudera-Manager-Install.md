In this step the installer is downloaded and executed as per [Step 1](https://www.cloudera.com/documentation/enterprise/6/6.3/topics/poc_run_installer.html) of the Cloudera Enterprise 6.3.x POC Installation Guide.

1. Download the installer:
```
wget https://archive.cloudera.com/cm6/6.3.0/cloudera-manager-installer.bin
```

2. Send the file to the `hadoop-manager` node:
```
scp cloudera-manager-installer.bin root@192.168.3.200:~/
```

3. SSH into the manager node with `ssh root@192.168.3.200`.

4. Change the installer to have execute permissions and run it:
```
chmod u+x cloudera-manager-installer.bin
sudo ./cloudera-manager-installer.bin
```
5. Read the Cloudera Manager README and `Next` though the prompts to complete the install.

6. When the installer completed make note of the Cloudera Manager Admin Console URL and execute the following command to observe the start-up process.
```
sudo tail -f /var/log/cloudera-scm-server/cloudera-scm-server.log
```

