* There is no other user than root, password is the default one : odroid
* UHS is enabled by default. Change it if your SDcard is not compatible (/media/boot/boot.ini)
* There are very fiew services running. Thus by default, there is no wifi, no bluetooth, etc.
* If you need wifi : systemctl enable wpa_supplicant
* Amiga emulator (amiberry) is configured to use .lha games (whdload)
* There is no console through display (no fbconsole driver). Only ssh or serial console. 
* Default cpu freq is set to 1728Mhz
* The board will shutdown if you exit retroarch
* The image is based on a custom kernel build which has not all default kernel modules and features (see https://github.com/jit06/linux/releases) 

To install, got to [How to install](How-to-Install)
