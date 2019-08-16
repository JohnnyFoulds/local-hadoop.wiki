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

## Web References
- SSH tip: Send commands remotely - https://www.cnet.com/news/ssh-tip-send-commands-remotely/
- How to Use SCP Command to Securely Transfer Files - https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/