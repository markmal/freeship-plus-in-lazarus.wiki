You can install FreeShip from ZIP file or from system package (like .deb or .rpm).
Currently only Debian package is supported.

**Installation from ZIP**
1. Create temporary directory
2. Copy _FreeShip*.zip_ file into it and unzip it.
3. You can install FreeShip into user space (your home) or into system space to be shared by multiple users.
3.a To install it into user space run _./install-user.sh_ 
3.b To install it into system space run _sudo ./install-system.sh_ 

**Uninstallation of FreeShip that has been installed from ZIP**
a. To uninstall it from user space _cd $HOME/FreeShip; ./uninstall-user.sh_
b. To uninstall it from system space _cd /usr/share/FreeShip; sudo ./uninstall-system.sh_

**Installation from Debian package** 
run _sudo dpkg -i freeship_<***>.deb_
Only system space installation from .deb is currently supported

**Unnstallation of Debian package** 
To uninstall software, but keep its configuration run _sudo dpkg -r freeship_
To uninstall software and purge its configuration run _sudo dpkg -P freeship_

