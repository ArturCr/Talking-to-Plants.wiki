# Configure OV2311 camera with raspberry pi

## 1. Wipe SD 
Tool used: [SD Memory Card Formatter for Windows Download](https://www.sdcard.org/downloads/formatter/eula_windows/SDCardFormatterv5_WinEN.zip)

## 2. Flash the SD with the latest copy of Raspian 32 bit 
Tool used: [Raspberry Pi Imager Windows](https://downloads.raspberrypi.org/imager/imager_latest.exe)

**!Make sure to enable setup with SSH or have an external keyboard ready**

## 3. SSH into the Pi 
Tool used: [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

## 4. Execute the commands:
* `sudo apt-get update`
* `sudo apt-get upgrade`
* `sudo reboot now`
* `sudo apt-get install libopencv-dev`

## 5. Follow [ArduCAM github](https://github.com/ArduCAM) instructions at:
[https://github.com/ArduCAM/MIPI_Camera/tree/master/RPI](https://github.com/ArduCAM/MIPI_Camera/tree/master/RPI)

**!Make sure to run the provided demo even if some errors are displayed as some are in reference to other cameras**

## Others
* This process is estimated to take 1:30 to 2:00 (due to the long waits for things to download)
* We should Aim to have a complete copy of the current configuration to avoid this problem
