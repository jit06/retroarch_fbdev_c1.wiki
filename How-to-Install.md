Download the latest release

Uncompress the archive, eg:
```bash
xz -d gamodroidC0_v1.0.img.xz
```

Write it to an emmc or sdcard, which must be at least 4GB, eg: 
```bash
sudo dd if=gamodroidC0_v1.0.img of=/dev/sdb bs=4M
```
**/dev/sdb is an example, change it according to your setup**

Boot your Odroid C1/C1+/C0 with it, you can now go to [Roms and scraper](Roms-and-scraper).