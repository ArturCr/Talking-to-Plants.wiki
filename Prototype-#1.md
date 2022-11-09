> ## Device and subsystem breakdown

![image](https://user-images.githubusercontent.com/35133970/200349626-2a61bbe0-628b-4565-8291-fae1c4f4f093.png)
1. OV1267
2. …
3. RP2040+DAC+(amp?)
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
Progress in this section has been difficult and thus a move to use Arduino SDK has been spearheaded by Flavia