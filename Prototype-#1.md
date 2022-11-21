## Device and subsystem breakdown

![image](https://user-images.githubusercontent.com/35133970/200349626-2a61bbe0-628b-4565-8291-fae1c4f4f093.png)
1. OV1267
2. 150283DS73103 (LED)
3. RP2040+DAC+opamp
4. Raspberry pi 3
5. ESP32 
6. Sony Spresence
7. Sony extension board

### A.Image Capture
A raspberry pi has been configured and the camera available has been installed. It currently only outputs the image locally (HDMI cable connected to raspberry pi and a display required).

{place image example here...}

+A SPI raspberry interface with an ESP is still missing

+An image compression compatible with a [2KB/s](https://gitlab.com/painlessMesh/painlessMesh/-/issues/242) is important 

+LED work is required including ordering the missing components. [#61](https://github.com/ArturCr/Talking-to-Plants/issues/61)

### B.Processing and compression
...

### C.IoT
All 5 ESP's have been bootloaded and have a limited version of Painlessmesh running (Wifi_feather_mesh_v2).

* Wifi_feather_mesh_v1 implemented an OTA(over-the-air firmware update script) but requires a button/switch to switch between update and running.

* Wifi_feather_mesh_v2 implements a simple version of painless mesh and has resulted in 2-node communication. For more nodes a battery interface is required, a painless mesh OTA exist and should be attempted to hopefully increase the life expectancy of the micro USB ports but it might require SD access (from spresence or 3rd party module) 


-Expect node speeds with painless mesh is [2KB/s](https://gitlab.com/painlessMesh/painlessMesh/-/issues/242)

+A Breadboard setup is urgently required and a PCB design is advised to allow for swifter iterations




### D. Spresense
* The board was bootloaded using Arduino SDK (requires download of Arduino IDE and these [steps](https://developer.sony.com/develop/spresense/docs/arduino_set_up_en.html#_installation_through_arduino_ide_board_manager))
* Board connected through USB to a laptop. If the board does not show up as a PORT then check USB cable (the cable itself must be both a charging and a data cable)

![image](https://user-images.githubusercontent.com/55638247/201211534-18600a76-4744-48d0-9719-cbde3c84b2fe.png)

* SD card inserted- if SD card storage exceeds 32 GB then it will likely NOT be formatted in FAT32. Sony Spresense SW can only handle FAT32 format, so the format of the SD card must be changed- follow these [steps](https://4ddig.tenorshare.com/sd-card/format-sd-card-to-fat32-in-windows-10.html#:~:text=FAT%20is%20the%20acronym%20for,require%20or%20support%20FAT32%20exclusively.)





## Tasks breakdown to achieve prototype one

### A


### B

Interface USB camera to Raspberry pi and get data out
> Output camera output as an image (.JPEG/.PNG/...) in a known location (All Content in a known folder)
> > Conver image to binary data file [compression is being addressed by .JPEG]
* goal: Take an image with the camera and make it into a file that can be opened in binary format.

Send and receive data UART between Raspberry pi and ESP32
* goal: Download a royalty-free image and using the UART library reconstruct the data on your computer screen

* goal: Make a backup on the raspberry pi and a guide on the wiki for the next time it is needed

### C


### D 
With Spresense Arduino get:
> Real-time by syncing with GPS Clock
> GPS location
> Read & Write to SD
* goal: Write a script that gives the current time when 't' is typed in the console, GPS ... 'g', read from SD ... 'r %location%', 
Write to SD ... 'w %location%'; !!!Only allow valid memory requests, The system must not crash errors must be raised for any input, also display an error is the GPS data is not yet valid!!! (you might want to make use the the LEDs for debugging)

