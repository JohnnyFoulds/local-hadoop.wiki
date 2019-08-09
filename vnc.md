For a stand alone [Lubuntu 19.04](http://cdimage.ubuntu.com/lubuntu/releases/19.04/release/lubuntu-19.04-desktop-amd64.iso) that was created on [VMWare vSphere](vSphere) I was going to follow the instructions on https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04 to install a VNC Server.

However since I am using vSphere a much more convenient option is to simply use [VMware Remote Console 10.0.6](https://my.vmware.com/web/vmware/details?productId=742&downloadGroup=VMRC1006).

VMWare tools are installed as normal:
```
sudo apt-get install open-vm-tools
sudo apt-get install open-vm-tools-desktop
```

## Web References
- Lubuntu – installing VNC server - https://homecircuits.eu/blog/lubuntu-installing-vnc-server/
- How to Install and Configure VNC on Ubuntu 18.04 - https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04
- VMware Remote Console 10.0.6 - https://my.vmware.com/web/vmware/details?productId=742&downloadGroup=VMRC1006
