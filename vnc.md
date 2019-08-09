For a stand alone [Lubuntu 19.04](http://cdimage.ubuntu.com/lubuntu/releases/19.04/release/lubuntu-19.04-desktop-amd64.iso) that was created on [VMWare vSphere](vSphere) the following commands were executed to install a VNC server. The VNC Service is not configured to run as a servers - refer to the following article if that is desired:
https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04

First a check is executed to ensure that no existing version of VNC is installed:
```
dpkg --get-selections | grep vnc
```

If nothing is installed `tightvncserver` can be installed with the following commands:
```
sudo apt-get update
sudo apt-get install tightvncserver
```

Next complete the initial VNC server configuration:
```
vncserver
```

Finally configure the startup commands to select the correct graphical desktop:
```
vncserver -kill :1
mv ~/.vnc/xstartup ~/.vnc/xstartup.bak

nano ~/.vnc/xstartup
```

Use the following as the file contents:
```
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
```

Then make the file executable and start the VNC server:
```
sudo chmod +x ~/.vnc/xstartup
vncserver
```

## Connecting to VNC Securely
Create a SSH tunnel on the machine you will be connecting from to ensure that your VNC session is secure:
```
ssh -L 5901:127.0.0.1:5901 -C -N -l user_name your_server_ip
```

You can then connect with the VNC client to: `localhost:5901`

## Web References
- Lubuntu – installing VNC server - https://homecircuits.eu/blog/lubuntu-installing-vnc-server/
- How to Install and Configure VNC on Ubuntu 18.04 - https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04

