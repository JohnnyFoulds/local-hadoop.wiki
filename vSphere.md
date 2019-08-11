## VMWare vSphere Installation

### Download The required Software
1. Download the [VMWare vSphere Hypervisor](https://www.vmware.com/go/get-free-esxi)
2. Download [Rufus](https://rufus.ie/) that will be used to create the bootable USB drive.

### Create the Bootable USB Drive
Open Rufus and select the ISO image downloaded in the previous step and click the `START` button.
[[images/rufus.png]]

If a warning appears stating that an obsolete version of menu.c32 is used click `Yes` to replace it. When the warning appears that all data will destroyed on the disk click `OK` to continue.

## Installing ESXi
1. Boot from the USB On the server.
2. When the menu appears press `ENTER` to start the installer.
3. Wait for the server to reboot and the installer menu to appear, then press `Enter` to continue.
4. Press `F11` to Accept the EULA agreement.
5. Select a second USB drive as the disk to install to that will remain in the server.
6. Select `US Default` as the keyboard layout.
7. Enter your `root password` for the new ESXi server.
8. After dismissing warnings that may appear, press `F11` to continue.
9. When the completion menu appears remove the installation USB drive and press `Enter` to reboot the server.
10. After the server reboots it will show the IP Address the server will be accessible from.

### HP ProLiant DL380 G5 Problem
1. My Server would not boot from the USB drive despite the boot order being correct in the BIOS setup. To resolve [this issue](https://ares.gobien.be/2013/06/vmware-esxi-5-1-on-usb-stick-wont-boot-proliant-dl380-g5/) I had to MBR instead of GPT when creating the bootable USB in Rufus.
2. On the server I was using for the configuration my CPU was not supported in ESXi 6.7 and I had to download [VMware ESXi 6.5 U2](https://www.dell.com/support/home/za/en/zabsdt1/drivers/driversdetails?driverid=ckc15).

## Basic Configuration
After logging in to the web console (https://server-pc in my case) with the `root` username and password you can do the following configuration.
1. Enter the license key: `Host > Manage > Licensing`.
2. Create a `New datastore`: `Storage > Datastores > New datastore` > `Create new VMFS datastore`. The main hard drive I had in the server already had a previous partition table I had to delete first before I could create the new data store: `Storage > Devices >Local VMWare Disk > Actions > Clear partition table`.
3. Upload an ISO to create Virtual Machines from: `Storage > [yourDatastore] > Datastore browser > Upload`

### NAS Datastore
To host ISO files a NFS datastore can be mounted that is external form the server. In my case I already had an OpenMediaVault NAS server with a decent amount of storage that is used as a media server which will be used to setup the NFS share to mount.

### Creating the NFS Share
1. Log on to the OpenMediaVault control panel.
2. Create a folder on the disk you want to use for the NFS Share - _I simply did a SSH into my OMV server and created the desired folder_.
3. Create a Shared Folder that points to the folder on disk - `Access Management > Shared Folders`
[[images/esxiDatastore-folder.png]]
4. Create the user for ESXi: `Access Management > User > Add`
5. Grant the user permissions to the shared folder: `Access Management > Shared Folders > Privileges`
4. Make sure NFS is enabled: `Services > NFS > Settings`
5. Create the NFS Share: `Services > NFS > Shares`

### Connect to the NFS Share
The new datastore can be added in VMWare ESXi with `Storage > Datastores > New datastore > Mount NFS datastore'
[[images/esxiDatastore-nfs.png]]

## Software Downloads
- VMware vSphere Hypervisor - https://www.vmware.com/go/get-free-esxi
- Rufus - https://rufus.ie/

## Video References
- What is VMware vSphere ESXi and vCenter? - https://www.youtube.com/watch?v=-Hltydu9PXk
- Installing VMware vSphere ESXi 6.5 - https://www.youtube.com/watch?v=upci95_IQYM
- Photon and Docker- https://www.youtube.com/watch?v=efPIljT3X4o

## Web References
- Plug-in the external USB drive to ESX Server directly to backup or copy - https://www.vladan.fr/plug-in-the-external-usb-drive-to-esx-server-directly-to-backup-or-copy/
- How to Access USB Storage in ESXi Shell - https://www.virtuallyghetto.com/2012/03/how-to-access-usb-storage-in-esxi-shell.html
- How to Set Up and Use Wake-on-LAN - https://www.lifewire.com/wake-on-lan-4149800
- Docker Optimized for VMware vSphere - https://vmware.github.io/photon/
- Docker Desktop - https://github.com/rogaha/docker-desktop
- Deploying OpenShift Container Platform 3 on VMware vSphere - https://access.redhat.com/articles/2745171
- VCSA 6.5: Failed to authentication with guest OS using supplied credentials - https://kb.vmware.com/s/article/51124