To install VMWare PowerCLI with PowerShellGet, run the PowerShell terminal as administrator and execute the following command:
```powershell
Install-Module -Name VMware.PowerCLI
```

If NuGet is not installed you will be prompted to do so before the installation continues.

___Please be aware that many of the commands will not work unless you have deployed a VMware vCenter Server Appliance___

## Test PowerCLI
You can test if PowerCLI can connect to your vSphere server by executing the following script:
```powershell
$EsxiHostName = '192.168.3.100'
$EsxiUser = 'root'
$EsxiPassword = '[your_password]'

Connect-VIServer -Verbose:$true -Server $EsxiHostName -User $EsxiUser -Password $EsxiPassword
```

If you get a warning that server certificate is invalid (when using a self signed certificate) the flowing command will allow you to accept this state:
```powershell
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false
```

## Reference Examples
All the reference examples show below are also available in the [Reference-Examples.ps1](https://github.com/JohnnyFoulds/local-hadoop/blob/master/PowerCLI/Reference-Examples.ps1) file.

### Get a list of all VMs
Once connected to the server a complete lists of VMs can be obtained using the following function:
```powershell
function show-vms
{
    $reportPath = $env:TEMP + '\VMReport.html'

    # get all the virtual machines and write the output to a html file
    $vms = Get-VM -Name *
    $vms | ConvertTo-Html | Out-File $reportPath

    # display the html file
    Start-Process $reportPath
}
```

### Start a Virtual Machine that is Powered Off
```powershell
function Run-VM([string]$vmName)
{
    # get the vm to start
    $vm = Get-VM -Server $server -Name $vmName
    #$vm | Get-View

    $powerState = $vm.PowerState
    if ($powerState -ne 'PoweredOff') {
        Write-Host("** The current state of the VM is ""$powerState"" and will not be started." )
    } 
    else {
        Write-Host("Starting: $vmName")
        Start-VM -VM $vm -Confirm
    }   
}
```

### Creating Snapshots
```powershell
function Create-Snapshot([string]$vmName, [string]$name, [string]$description) {
    $vm = Get-VM -Server $server -Name $vmName

    New-Snapshot -Server $server -VM $vm -Name $name -Description $description -Quiesce
}
```

### Create a new VM
```powershell
function Create-VM([string]$vmName, [string]$datastore) {
    $datastore = Get-Datastore -server $server -Name $datastore
    New-VM -Name $vmName -Datastore $datastore -DiskGB 20 -MemoryGB 2    
}
```

## Installing VMWare vCenter
It is quite limiting to use PowerCLI without vCenter, so to simplify the scripts used in this project the VMware vCenter Server Appliance was download and deployed with the help of the instructions found in the __Video References__ section.

- It should be noted that it is impossible to deploy an old version such as `VMware-VCSA-all-6.5.0-4602587.iso` because it contains an expired root password -https://kb.vmware.com/s/article/51124. 
- `VMware-VCSA-all-6.5.0-14020092.iso` was deployed to my lab environment.
- It is also important to know that if your ESXi host is 6.5 you cannot use a later version such as `VMware-VCSA-all-6.7.0-14070457.iso`.
- Remember to configure the IP and DNS name for vCenter on your router.

### Watching Log Files
If you use the Windows UI Installer the installation progress can be monitored by watching the log file:
```
tail -f /mnt/c/Users/[USER_NAME]/AppData/Local/Temp/vcsaUiInstaller/installer-[LOG_ID].log
```

On Linux this would be:
```
tail -f /tmp/vcsaUiInstaller/installer-[LOG_ID].log
```

### Installation Frustration
I found the deployment of VMWare vCenter 5.6 to be an extremely frustrating process, the install also get stuck at 81%, watching the log file a number of the following errors appeared:
```
error: Request timed out after 30000 ms, url:  https://192.168.3.100:443/guestFile?id=6&token=
```

This is what I ended up doing in the end:
1. Mount the outdated `VMware-VCSA-all-6.5.0-4602587.iso` file.
2. Run `\vcsa-ui-installer\win32\installer.exe`
3. Enter all the settings required in the wizard and click `Finish`
4. From the WSL: `tail -f /mnt/c/Users/vexed/AppData/Local/Temp/vcsaUiInstaller/installer*.log`
5. Wait for the progress to reach about 75% and `Launce remote console` for the new VM in ESXi, after the VMWare splash image press `e`.
in the boot menu find the line that starts with “linux” enter this “rw init=/bin/bash” at end of the line and press F10.
let machine boot and you will see “root@~~~#”, after that type “passwd” press enter and type the new root password.
then type “umount /” hit enter.
type “reboot -f”

6. Launched the Management Console from VCSA (`F2` Customize system) and reset VCSA appliance root password with the same one given during installation wizard.

## Video References
- How to install and configure VMware vCenter Server Appliance 6.7 - https://www.youtube.com/watch?v=U-rilkWMkO4
- Deploy and Configure a vCenter Server Appliance - https://www.youtube.com/watch?v=5pow0QMX1GI
- How to install and configure VMware vCenter 6.5 Appliance - https://www.youtube.com/watch?v=gdwZb17H0t8
- Installing and Configuring VMware vCenter 6.5 (vCSA) - https://www.youtube.com/watch?v=uW6qanEATrc

## Web References
- How to clone VMs if VMware vCenter is unavailable - https://www.vmwareblog.org/clone-vms-vmware-vcenter-unavailable/
- Verifying time synchronization across an ESX/ESXi host environment - https://kb.vmware.com/s/article/1003736
- How to Deploy Virtual Machines in vSphere Using PowerCLI - https://www.businessnewsdaily.com/11038-use-powercli-vsphere-deployment.html
- How to Install PowerCLI on Ubuntu Linux 18.04 LTS - https://www.altaro.com/vmware/install-powercli-ubuntu-linux-18-04-lts/
- How to Deploy a VM using PowerCLI and customized settings using a PowerCLI CustomizationSpec - http://powershelldistrict.com/powercli-oscustomizationspec/
- vSphere PowerCLI Reference: New-VM - https://pubs.vmware.com/vsphere-51/index.jsp?topic=%2Fcom.vmware.powercli.cmdletref.doc%2FNew-VM.html
- How to Deploy Virtual Machines in vSphere Using PowerCLI - https://www.businessnewsdaily.com/11038-use-powercli-vsphere-deployment.html
- Deploy VMware VMs with PowerCLI and MDT - https://4sysops.com/archives/deploy-vmware-vms-with-powercli-and-mdt/
- VMware PowerCLI Blog - https://blogs.vmware.com/PowerCLI/2014/05/working-customization-specifications-powercli-part-1.html
- VCSA installation stuck at 80% - https://communities.vmware.com/thread/582614
- “The password change operation failed” on VCSA - https://marcjenkins.blog/2018/05/03/the-password-change-operation-failed-on-vcsa/
- How to deploy the vCenter Server Appliance (VCSA) 6.5 running on VMware Fusion & Workstation? - https://www.virtuallyghetto.com/2016/10/how-to-deploy-the-vcenter-server-appliance-vcsa-6-5-running-on-vmware-fusion-workstation.html