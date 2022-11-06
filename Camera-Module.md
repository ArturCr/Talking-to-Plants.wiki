# Global Shutter Cameras
## 1. Overview
* **First camera model in use "[Arducam 2MP OV2311 Global Shutter NoIR Mono Camera Module for Raspberry Pi](https://www.arducam.com/product/arducam-ov2311-mipi-2mp-mono-global-shutter-camera-module-for-raspberry-pi/)"** [here forth addresedas CAM1]
* The camera is a key componet of the system as it is data **only data input** of the system.
* This component interfaces with the main processor in the system. Idealy the [Sony spresense](https://developer.sony.com/develop/spresense/) board. However for the first prototype a [Raspberry pi 3](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/) has been used.

* Dictionary and Key Words: [Global Shutter](https://www.arducam.com/products/camera-breakout-board/global-shutter-camera/), NoIR, Mono Camera

## 2. Interfaces
* CAM1 comes avaible with a 15 pin and and 22 pin MIPI CSI(Camera Serial Interface). Making the system compatible with a raspberry pi 2 or greater and a reasberry pi zero respectively. [To due the long waits to get a camera with a differnt interface this camera been picked]

* For future we currently have 2 main currently. We can use Matei's interface or implement the CAM2 drivers in the [Sony spresense](https://developer.sony.com/develop/spresense/), to be able to transition our main processor.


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
* Expand on general task specific constraints (bandwidth, power consumption....)

## 5. Analysis

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<body lang=EN-GB style='tab-interval:36.0pt'>
<!--StartFragment-->

Option | Option Specifications | Why was it chosen as a contender? | To what degree does it satisfy the general constraints? | Where to buy? Price?   (optional) | Documentation?   Good/Lacking? | Any additional advantages/disadvantages/comments? | Interface with the overall system
-- | -- | -- | -- | -- | -- | -- | --
 CAM1 | ? | It is a global shuter camera that we can swiftly interface with for the first prototype (it was readily available) | ... | [Arducam distributers($100)](https://www.uctronics.com/https-www-uctronics-com-index-php-arducam-ov2311-mipi-2mp-global-shutter-mono-camera-module-html-2267.html) + Amazon... | [Github](https://github.com/ArduCAM/MIPI_Camera/tree/master/RPI)👍 [Datasheet](https://www.uctronics.com/download/Amazon/B0322_OV2311_Global_Shutter_UVC_Camera_Datasheet.pdf)👎  | ... | **MIPI CSI** while with a rasberry processor

<!--EndFragment-->
</body>

</html>

## 6. Testing
* CAM1 while connected to a rasberry pi has been able to capture images and a qualitatise analysis concluded the results were very promising. [Guide to reproduce results](https://github.com/ArturCr/Talking-to-Plants/wiki/Configure-OV2311-camera-with-raspberry-pi#configure-ov2311-camera-with-raspberry-pi), further improvents are required: 
> 1. Mechanical mount for camera 
> 2. Image extration form rasberry pi 
> 3. Set up documentation with pictures

Provide the full details of any implementation, testing, experiments (refer to above options if more than one was tested)

## 7. Conclusions and Further Work (at this point in time)
* The CAM1 with Raspberry pi configuration seems capable of being an analog to the [Sony spresense](https://developer.sony.com/develop/spresense/) board for the first prototype if further delays are experienced. However shifting to the Sony platform is a worthy secoundary goal. 



