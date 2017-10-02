# Materials
We started with: 
- fresh Raspberry Pi 3 ($35)
- blank 32gb microSD card ($17)
- used dell monitor ($11)
- 1' x 2' acrylic 2-way mirror ($27)
- 9 feet 2x4 ($3)
- 1 piece leftover plywood
- 24 deck screws ($5)
- 1 hand saw
- ryobi drill

total consumed material cost: ~$85

![izak_buying_monitor](https://github.com/dqlynch/smart-mirror/blob/master/docimgs/20170922_205438.jpg)
![unicorn_car](https://github.com/dqlynch/smart-mirror/blob/master/docimgs/20170922_212726.jpg)

# MHACKS
## MHACKS BEGINS
We were given 36 hours to finish the project start to finish.

### Saturday 12AM - 3AM
We started with setting up the Raspberry Pi. We had issues installing ubuntu, and eventually went with the default raspbian OS. We also had issues with the monitor we were using, as it used an HDMI-to-DVI, but the pi doesn't recognize the cable and defaults to an analog output, so we had to force an hdmi display in the boot config files.
![pretzel-fuel](https://github.com/dqlynch/smart-mirror/blob/master/docimgs/20170923_023542.jpg)

### Saturday 3AM - 7AM
After getting the raspberry pi set up, we started working on the UI backend. We wrote the code to poll an open weather API for the weather/temperature, and configured a reddit bot to search for good memes.

### Saturday 11AM - 3PM
Wrote the UI for the mirror. Neither of us had used any python GUI frameworks before, so Izak played around with the layout system. Dylan worked on getting the raspberry pi to run a web server so we could start the UI from another device.
![ui](https://github.com/dqlynch/smart-mirror/blob/master/docimgs/20170923_132515.jpg)
![bad-ui](https://github.com/dqlynch/smart-mirror/blob/master/docimgs/20170923_163730.jpg)

### Saturday 3PM - 11PM
Izak: More work on the UI. Making everything pretty, getting weather icons, and fixing weather to update periodically. 
Dylan: Changing UI to read memes from a local directory so another process could update/control the memes without having to interact with the UI endpoints.
![ui-good](https://github.com/dqlynch/smart-mirror/blob/master/docimgs/20170923_223408.jpg)