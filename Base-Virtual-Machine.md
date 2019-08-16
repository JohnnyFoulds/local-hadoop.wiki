This page describes how the base CentOS 7.6 Virtual Machine is created on which the cluster nodes will be based.

## Create the new VM
```powershell
# connect to the vCenter server
$server = Connect-VIServer -Verbose:$true -Server $vCenterHostName -User $vCenterUser -Password $vCenterPassword

# create the new virtual machine
$vm = New-VM -Server $server -Name "Base Linux Machine" -GuestId "centos7_64Guest" -Datastore $datastore -VMHost $vmHost -NumCpu 2 -DiskGB 40 -DiskStorageFormat Thin -MemoryGB 2 -CD
  
# select installation iso to mount
Get-CDDrive -VM $vm | Set-CDDrive -IsoPath "[omvDatastore] iso\CentOS-7-x86_64-DVD-1810.iso" -StartConnected $true -Confirm:$false

# start the virtual machine
Start-VM -VM $vm
```

## Install CentOS
1. Select `English` as the language and click `Continue`.
2. Click on `INSTALLATION DESTINATION`, select the `40 GiB` VMWare Virtual disk and click the `Done` button in the top left.
3. Click on `Begin Installation`.
4. Click on `ROOT PASSWORD`, enter the password and click `Done`.
5. Click on `USER CREATION`, create a user with full name `Administrator` and User name `admin`, choose a password for the user, then click `Done`.
6. Wait for the installation to complete then click `Reboot`.
7. Log in as the `root` user and enter `shutdown -h now` to turn of the VM.

## Create a snapshot
```powershell
# connect to the vCenter server
$server = Connect-VIServer -Verbose:$true -Server $vCenterHostName -User $vCenterUser -Password $vCenterPassword

# create a snapshot of the base machine
$vm = Get-VM -Server $server -Name "Base Linux Machine"
New-Snapshot -Server $server -VM $vm -Name "Clean Install" -Description "Clean installation of CentOS 7 with admin user created" -Quiesce
```