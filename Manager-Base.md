The page describes how the base Hadoop Manager Virtual Machine is created from which the nodes will be cloned.

## Create the Manager Base
```powershell
# connect to the vCenter server
$server = Connect-VIServer -Verbose:$true -Server $vCenterHostName -User $vCenterUser -Password $vCenterPassword

$vm = Get-VM -Server $server -Name "Base Linux Machine"
$snapshot = Get-Snapshot -VM $vm -Name "Clean Install"

# create the manager machine based on the snapshot
$cloneParams = @{
    'Name' = 'Hadoop Manager Node'
    'Datastore' = $datastore 
    'VM' = $vm
    'DiskStorageFormat' = 'Thin'
    'VMHost' = $vmHost
    'LinkedClone' = $null
    'ReferenceSnapshot' = $snapshot
}

# clone the vm
$managerVM = New-VM @cloneParams

# add cpu cores and memory
Set-VM -VM $managerVM -NumCpu 4 -MemoryGB 8 -Confirm:$false

# start the virtual machine
Start-VM -VM $managerVM
```

## Configure Node Network
1. Using the VM console log in as root and type `ip addr | grep ens` to get the name of the network adapter.
2. Bring the interface up using this name, for example: `ifup ens192`
3. Use the first command (`ip addr | grep ens`) again to get the ip address that can be used to SSH into the host.

```

```


## Web References
- SSH tip: Send commands remotely - https://www.cnet.com/news/ssh-tip-send-commands-remotely/
- How to Use SCP Command to Securely Transfer Files - https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/
- How To Run Shell Script or Command On Remote With SSH - https://www.poftut.com/run-shell-script-command-remote-ssh/
- Bash scripting cheatsheet - https://devhints.io/bash
- Getopts - https://www.shellscript.sh/tips/getopts/
- BASH command output to the variable - https://linuxhint.com/bash_command_output_variable/
- Bash tips: Colors and formatting - https://misc.flogisoft.com/bash/tip_colors_and_formatting