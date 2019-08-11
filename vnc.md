For a stand alone [Lubuntu 19.04](http://cdimage.ubuntu.com/lubuntu/releases/19.04/release/lubuntu-19.04-desktop-amd64.iso) that was created on [VMWare vSphere](vSphere) I was going to follow the instructions on https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04 to install a VNC Server.

However since I am using vSphere a much more convenient option is to simply use [VMware Remote Console 10.0.6](https://my.vmware.com/web/vmware/details?productId=742&downloadGroup=VMRC1006).

To get the `vmrc://` link than can be saved open the Google Chrome developer tools when selecting to open the console from the Actions menu, the URL should look something like this:

[vmrc://clone:cst-52face01-97f1-8d12-a00d-49df6ebc9e0e--tp-47-82-97-CE-C5-F1-3C-20-15-CC-33-3C-38-95-34-1A-50-CF-78-54@server-pc/?moid=1](#)

VMWare tools are installed as normal:
```
sudo apt-get install open-vm-tools
sudo apt-get install open-vm-tools-desktop
```

## Copy & Paste
By default Copy and Paste Options in VMRC is disabled, but it can be enabled by adding the Configuration Parameters below via `Select VM > Edit Settings > VM Options > Advanced > Edit Configuration`

| Key                           | Value |
| ----------------------------- | ----- |
| isolation.tools.copy.disable  | FALSE |
| isolation.tools.paste.disable | FALSE |

The VM will have to be restarted for this settings to take effect.

## Web References
- Lubuntu – installing VNC server - https://homecircuits.eu/blog/lubuntu-installing-vnc-server/
- How to Install and Configure VNC on Ubuntu 18.04 - https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04
- VMware Remote Console 10.0.6 - https://my.vmware.com/web/vmware/details?productId=742&downloadGroup=VMRC1006
- Enable the Copy and Paste in VMRC (Virtual Machine Remote Console) - http://virtualization24x7.blogspot.com/2016/08/enable-copy-and-paste-in-vmrc-virtual.html
