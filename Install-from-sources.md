# Base install
**Beware : building depends on retropie's upstream and may not work because of compilation and / or patch failure because of changes.**

Get my custom tiny-ubuntu from https://github.com/jit06/tiny-ubuntu and start your Odroid C1/C1+/C0 with it.
Ensure that the auto-upgrade is disabled in /etc/apt/apt.conf.d/20auto-upgrades:
```bash
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Unattended-Upgrade "0";
```
Reboot to be sure then:
```bash
git clone --depth 1 https://github.com/jit06/retroarch_fbdev_c1
cd /root/retroarch_fbdev_c1
./build.sh
```

The build script does some tests at the end of the process to control if everything has beem correctly installed.
If this check does not print any problem, you can reboot your board, after some seconds you should see retroarch running (hdmi display)

In retroarch, go to online updater and update the following:
* Core info files
* assets
* joypad profiles
* cheats
* databases
* overlay
* glsl shaders

You can then go to [Roms and scraper](Roms-and-scraper)

Note that it takes several hours to compile and setup everything. Basicaly, it's a customized Retropie install without emulationstation, so most if not all Retropie docs are valid.

# Bulding special flavours
starting with V3, there are new scripts that allow to change / add some special features:
* enable_cvbs.sh : change output to CVBS in uboot and linux. Set default overscan suitable for this kind of display.
* enable_usb_sound.sh : set default sound output to card 1 (eg usb sound card) instead of HDMI. It also add to audio buffers to limit suttering (but add a little bit of latency)
* enable_batterymon.sh : add battery monitoring to retroarch for Odroid C0
* enable_GPIOJoypad.sh : add support for my GPIO joypad driver (see https://github.com/jit06/gpio_joypad) 