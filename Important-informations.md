* There is no other user than root, password is the default one : odroid
* Uhs is enabled by default. Change it if your SDcard is not compatible (/media/boot/boot.ini)
* some services disabled : rsyslog, ModemManager, pppd-dns, wpa_supplicant, loadcpufreq
* If you need wifi : systemctl enable wpa_supplicant
* Amiga emulator (amiberry) is configured to use .lha games (whdload)
* tty1 is disabled, use another one or serial or ssh to login
* Default cpu freq is set to 1728Mhz
* The board will shutdown if you exit retroarch. 

To install, got to [How to install](How-to-Install)
