## Copie your ROMS

Roms must be in /root/RetroPie/roms  
Bios must be in /root/RetroPie/BIOS

If you boot from an emmc and have a microSD, the microSD will automatically be mounted to /root/Retropie at boot.

## Scraper

Retroarch scraper is ready to use, but it may not found all your games and does not support video previews.  
Fbneo dat files are present in /root/.config/retroarch to get good naming with retroarch scraper

Gamodroid include a custom scraper based on skyscraper. To use it, you need to login on your odroid board either with ssh or with a serial console.

The scraper is in /root/retroarch_fbdev_c1/scraper, you can get help on how to use it by typing
```bash
./scraper.sh -h
```

To scrap all you roms for the first time : 
```bash
./scraper.sh -s -g -p`
```

If you already have a rom collection that has been scraped with skyscraper in emulationstation format, you can use existing gamelist.xml files and only generate retroarch playlists:
```bash
./scraper.sh -p
```

After scraping has finished, you need to restart retroarch (or reboot) to see your games.
If you scraped videos, they can be display by pressing start button. The video of the current game will be displayed in the left upper corner)