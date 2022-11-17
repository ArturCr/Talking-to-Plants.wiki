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