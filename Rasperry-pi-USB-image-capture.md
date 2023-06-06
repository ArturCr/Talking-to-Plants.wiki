![image](https://user-images.githubusercontent.com/35133970/216776226-7336a45b-0df0-4eb2-a0cf-d48a5adef60d.png)

# Rasperry pi USB image capture

## Get a video feed for calibration and adjustments
* Requires display

1. Open VLC

![image](https://user-images.githubusercontent.com/35133970/202493568-ff53ec7a-c5a4-4ecc-9e7e-b3c93a628761.png)

2. Ctrl+C
3. "Video device name" = /dev/video0

## Get JPEG image
1. open Terminal
2. `cd Picture`
3. `fswebcam -r 1280x720 --no-banner image1.jpg`

**Running Step 3 again will overwrite the image. Change the name [image1.jpg] to a relevant name for every image**


## Install image capture libraries
1. open Terminal
2. Follow instructions from [https://raspberrypi-guide.github.io/electronics/using-usb-webcams](https://raspberrypi-guide.github.io/electronics/using-usb-webcams)

***

# Global Shutter Cameras
## 1. Overview
* **First camera model in use "[Arducam 2MP OV2311 Global Shutter NoIR Mono Camera Module for Raspberry Pi](https://www.arducam.com/product/arducam-ov2311-mipi-2mp-mono-global-shutter-camera-module-for-raspberry-pi/)"** [here forth addressed as CAM1]
* The camera is a key component of the system as it is data **only data input** of the system.
* This component interfaces with the main processor in the system. Ideally the [Sony spresense](https://developer.sony.com/develop/spresense/) board. However, for the first prototype, a [Raspberry pi 3](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/) has been used.

* Dictionary and Key Words: [Global Shutter](https://www.arducam.com/products/camera-breakout-board/global-shutter-camera/), NoIR, Mono Camera

## 2. Interfaces
* CAM1 comes available with a 15-pin and 22-pin MIPI CSI(Camera Serial Interface). Making the system compatible with a raspberry pi 2 or greater and a raspberry pi zero respectively. [To due the long waits to get a camera with a different interface this camera has been picked]

* For the future we currently have 2 main options currently. We can use Matei's interface or implement the CAM2 drivers in the [Sony spresense](https://developer.sony.com/develop/spresense/), to be able to transition our main processor.


## 3. CAM1 features

| Descriptor | Value |
| ------------- | ------------- |
Camera Driver|Arducam
Focus Type|Manual
Form Factor|40×40
Frame Rates|60fps
Interface|MIPI
IR sensitivity|IR sensitive
Lens Mount|M12 Mount
Resolution|1-2MP
Sensor Color|monochrome
Shutter Type|Global Shutter
Sensor| Global Shutter OV2311 Monochrome
Pixel size| 3 µm x 3 µm
Active array size| 1600 x 1300
Optical Format size| 1/2.9″
Maximum image transfer rate| 1600 x 1300| 60 fps
Support for image sizes| 1600 x 1300, 1280 x 720, 640 x 480
Input clock frequency| 6~27 MHz
Max S/N ratio| 37.4 dB
Dynamic range| 68 dB
Lens Thread| M9 x 0.25P
Lens Field of View(FoV)| 55°(H)
IR Sensitivity| without IR filter, sensitive to IR
Output interface| 2-lane MIPI
Output formats| RAW 8/10 bit
Minimum exposure time| 1 row period (11.3us at the resolution of 1600×1300 on Raspberry Pi)



## 4. System Constraints
* Expand on general task-specific constraints (bandwidth, power consumption....)

## 5. Analysis



Option  | CAM1
-- | --
Option Specifications | ?
Why was it chosen as a contender? | It is a global shutter camera that we can swiftly interface with for the first prototype (it was readily available)
To what degree does it satisfy the general constraints? | ...
Where to buy? Price?   (if applicable) | [Arducam distributors($100)](https://www.uctronics.com/https-www-uctronics-com-index-php-arducam-ov2311-mipi-2mp-global-shutter-mono-camera-module-html-2267.html) + Amazon... 
Documentation?   Good/Lacking? | [Github](https://github.com/ArduCAM/MIPI_Camera/tree/master/RPI)👍 [Datasheet](https://www.uctronics.com/download/Amazon/B0322_OV2311_Global_Shutter_UVC_Camera_Datasheet.pdf)👎[datasheet2](https://www.arducam.com/docs/uvc-camera-module/access-camera-demo/how-to-access-arducam-ov2311-global-shutter-uvc-camera-using-external-trigger-snapshot-mode/)  
Any additional advantages/disadvantages/comments? | ... 
Interface with the overall system | **MIPI CSI** while with a raspberry processor




## 6. Testing
* CAM1 while connected to a raspberry pi has been able to capture images and a qualitative analysis concluded the results were very promising. [Guide to reproduce results Configure OV2311 camera with raspberry pi](https://github.com/ArturCr/Talking-to-Plants/wiki/Configure-OV2311-camera-with-raspberry-pi#configure-ov2311-camera-with-raspberry-pi), further improvements are required: 
> 1. Mechanical mount for camera 
> 2. Image extraction from raspberry pi 
> 3. Set up documentation with pictures

Provide the full details of any implementation, testing, and experiments (refer to the above options if more than one was tested)

## 7. Conclusions and Further Work (at this point in time)
* The CAM1 with Raspberry pi configuration seems capable of being an analog to the [Sony spresense](https://developer.sony.com/develop/spresense/) board for the first prototype if further delays are experienced. However, shifting to the Sony platform is a worthy secondary goal. 


***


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

