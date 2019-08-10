To install VMWare PowerCLI with PowerShellGet, run the PowerShell terminal as administrator and execute the following command:
```powershell
Install-Module -Name VMware.PowerCLI
```

If NuGet is not installed you will be prompted to do so before the installation continues.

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
Please note that the `Start-VM` command requires vCenter and will result in an error. It is still useful to illustrate how to determine if a VM is off.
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
This is unfortunately another function that will not work without vCenter.
```powershell
function Create-Snapshot([string]$vmName, [string]$name, [string]$description) {
    $vm = Get-VM -Server $server -Name $vmName

    New-Snapshot -Server $server -VM $vm -Name $name -Description $description -Quiesce
}
```

## Installing VMWare vCenter
It is quite limiting to use PowerCLI without vCenter, so to simplify the scripts used in this project the VMware vCenter Server Appliance was download from https://my.vmware.com/web/vmware/details?productId=614&downloadGroup=VC650 and deployed with the help of the instructions found at https://www.youtube.com/watch?v=gdwZb17H0t8.

## Video Reference
- How to install and configure VMware vCenter 6.5 Appliance - https://www.youtube.com/watch?v=gdwZb17H0t8

## Web References
- How to clone VMs if VMware vCenter is unavailable - https://www.vmwareblog.org/clone-vms-vmware-vcenter-unavailable/
- How to Deploy Virtual Machines in vSphere Using PowerCLI - https://www.businessnewsdaily.com/11038-use-powercli-vsphere-deployment.html
- How to Install PowerCLI on Ubuntu Linux 18.04 LTS - https://www.altaro.com/vmware/install-powercli-ubuntu-linux-18-04-lts/
- How to Deploy a VM using PowerCLI and customized settings using a PowerCLI CustomizationSpec - http://powershelldistrict.com/powercli-oscustomizationspec/

