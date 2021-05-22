**Beware : building depends on retropie's upstream and may not work because of compilation and / or patch failure because of changes.**

get official ubuntu minimal 18.04 from Hardkernel and start your Odroid C1/C1+/C0 with it, then : 
```bash
apt-get update && apt-get install git
git clone --depth 1 https://github.com/jit06/retroarch_fbdev_c1
cd /root/retroarch_fbdev_c1
./build.sh
```

If the check script does not print any problem, you can reboot your board, after some seconds you should see retroarch running (hdmi display)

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