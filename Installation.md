You can install FreeShip from ZIP file or from system package (like .deb or .rpm).
Currently only Debian package is supported.

**Installation from ZIP** 

1. Create temporary directory
1. Copy _FreeShip*.zip_ file into it and unzip it.
1. You can install FreeShip into user space (your home) or into system space to be shared by multiple users.
 * a) To install it into user space run `./install-user.sh`
 * b) To install it into system space run `sudo ./install-system.sh`

**Uninstallation of FreeShip that has been installed from ZIP**

 * a) To uninstall it from user space `cd $HOME/FreeShip; ./uninstall-user.sh`
 * b) To uninstall it from system space `cd /usr/share/FreeShip; sudo ./uninstall-system.sh`

**Installation from Debian package**
 
run `sudo dpkg -i freeship_***.deb`
Only system space installation from .deb is currently supported

**Unnstallation of Debian package**

 * To uninstall software, but keep its configuration run `sudo dpkg -r freeship`
 * To uninstall software and purge its configuration run `sudo dpkg -P freeship`

