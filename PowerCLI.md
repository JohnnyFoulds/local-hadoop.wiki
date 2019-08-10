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

## Web References
- How to clone VMs if VMware vCenter is unavailable - https://www.vmwareblog.org/clone-vms-vmware-vcenter-unavailable/
- How to Deploy Virtual Machines in vSphere Using PowerCLI - https://www.businessnewsdaily.com/11038-use-powercli-vsphere-deployment.html
- How to Install PowerCLI on Ubuntu Linux 18.04 LTS - https://www.altaro.com/vmware/install-powercli-ubuntu-linux-18-04-lts/
- How to Deploy a VM using PowerCLI and customized settings using a PowerCLI CustomizationSpec - http://powershelldistrict.com/powercli-oscustomizationspec/

