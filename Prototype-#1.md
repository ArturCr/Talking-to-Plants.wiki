# Device and subsystem breakdown

![image](https://user-images.githubusercontent.com/35133970/203316805-458b82de-15f6-4af9-9a91-ecf5786b956c.png)
1. OV1267
2. 150283DS73103 (LED)
3. RP2040+DAC+opamp
4. Raspberry pi 3
5. ESP32 
6. Sony Spresense
7. Sony extension board

# Presentation
## Device #1
1. An image is captured by the Raspberry pi using the USB camera with the code at [Talking-to-Plants/Raspberrypi_scripts/Capture.py](https://github.com/ArturCr/Talking-to-Plants/blob/main/Raspberrypi_scripts/Capture.py)
2. The image gets compressed (for this prototype it gets cropped) [about 180kb to 3*3kb messages] {not done}
3. This gets bit Streamed from the Raspberry pi to the ESP32 over UART {raspberry pi code} {code for SPI}
4. This message gets Sent out through an intermediary esp32 node onto Device #2

## Device #2
1. connects to the mesh
2. gets a list of all the members on the network
3. receives the message from Device #1 
4. Produces a reader of the cropped images on the computer

## Device #3
1. Provides a terminal through the computer that provides:
> * Read / Write access to an SD card on the Presence
> * Connects over GPS and outputs GPS data to the computer terminal



# Key insights
## A.Image Capture
A raspberry pi has been configured and the camera available has been installed. It currently only outputs the image locally (HDMI cable connected to raspberry pi and a display required).

{place image example here...}

+A SPI raspberry interface with an ESP is still missing

+An image compression compatible with a [2KB/s](https://gitlab.com/painlessMesh/painlessMesh/-/issues/242) is important 

+LED work is required including ordering the missing components. [#61](https://github.com/ArturCr/Talking-to-Plants/issues/61)

## B.Processing and compression
...

## C.IoT
All 5 ESP's have been bootloaded and have a limited version of Painlessmesh running (Wifi_feather_mesh_v2).

* Wifi_feather_mesh_v1 implemented an OTA(over-the-air firmware update script) but requires a button/switch to switch between update and running.

* Wifi_feather_mesh_v2 implements a simple version of painless mesh and has resulted in 2-node communication. For more nodes a battery interface is required, a painless mesh OTA exist and should be attempted to hopefully increase the life expectancy of the micro USB ports but it might require SD access (from spresence or 3rd party module) 


-Expect node speeds with painless mesh is [2KB/s](https://gitlab.com/painlessMesh/painlessMesh/-/issues/242)

+A Breadboard setup is urgently required and a PCB design is advised to allow for swifter iterations




## D. Spresense
* The board was bootloaded using Arduino SDK (requires download of Arduino IDE and these [steps](https://developer.sony.com/develop/spresense/docs/arduino_set_up_en.html#_installation_through_arduino_ide_board_manager))
* Board connected through USB to a laptop. If the board does not show up as a PORT then check USB cable (the cable itself must be both a charging and a data cable)

![image](https://user-images.githubusercontent.com/55638247/201211534-18600a76-4744-48d0-9719-cbde3c84b2fe.png)

* SD card inserted- if SD card storage exceeds 32 GB then it will likely NOT be formatted in FAT32. Sony Spresense SW can only handle FAT32 format, so the format of the SD card must be changed- follow these [steps](https://4ddig.tenorshare.com/sd-card/format-sd-card-to-fat32-in-windows-10.html#:~:text=FAT%20is%20the%20acronym%20for,require%20or%20support%20FAT32%20exclusively.)





# Tasks breakdown to achieve prototype one

## A
### A1. 3D print camera mount with the aim: [Free]
> Protect it doing transport  
> Make the camera stand-alone and not move relative to the world (ideally with areas for screws)  
> Make the camera angle adjustable make it adjustable relative to the mount
* Goal: Produce physical camera mount

### A2. Simulate LED and possible LED configurations
> Devise the led Testing Setup!  
> Buy the selected LEDs, filters, Beamsplitters
> > 3D print housing (for LED characterization {& if applicable for field tests})
* Goal: Produce experimental setup explanation (including considerations of variable), Simulation results, Purchase approvals,
Produce physical LED Housing

### A3. lighting PCBs:
> LED Driver [with the components in order 2 with consideration for the pico board]

> LED Board 1  

> Program the raspberry pi **pico** as a Sine wave generator (if applicable arbitrary wave generator) by the use of lookup tables {it might be best to compute the lookup tables on your computer and upload it to the pico}

* Goal: Display LED light fluctuation and oscilloscope results for a 0.1 Hz wave


### A4. Get camera data to Spresence SD card

## B
### B1. Interface USB camera to Raspberry pi and get data out
> Output camera output as an image (.JPEG/.PNG/...) in a known location (All Content in a known folder)
> > Conver image to binary data file [compression is being addressed by .JPEG]
* Goal: Take an image with the camera and make it into a file that can be opened in binary format.

### B2. Send and receive data UART between Raspberry pi and ESP32
* Goal: Download a royalty-free image and using the UART library reconstruct the data on your computer screen

### B3. Backup [Waiting on SD]
* Goal: Make a backup on the raspberry pi and a guide on the wiki for the next time it is needed

### B4. Identify what is required for starting work on image compression... start image compression work **preferable on Spresence**

## C
### C0. Prepare Nodes  
* Goal Soldering switches and new pigtails to the batteries {!?!?node board update considerations!?!?}

> ### C1. Node transfer speed test  
> Devise and test the max transfer speed test between 2 (ESP) nodes with painless mesh {use free domain text and measure data integrity and receiver}  
> * Goal: Produce experimental setup explanation (including considerations of variable)

> ### C2. Node Chain message  
> Code and configure a version of the painless mesh that communicates to specific nodes (not broadcast)
> * Goal: Chain message data from Node A->B->C and get the data out at C. On command at A node B will follow and node C will invert the LED state from B

> ### C3. Get a list of all nodes in a mesh [Free once task 2 is completed]
> * Goal: Detect the introduction of a new node and a loss of a node (Gateway Rollcall simulation) {idealy find a way node A cannot see node C but account for it, mesh IDs might not be consistent in between session feel free to test this or/and use Mac addresses for ID}

### C4.Node PCB to unlock ESP32 features
> EEPROM for wires updates
> Easy UART, SPI & GPIO board interface
> Disable rectifier for faster charging
> without affecting the wiki antenna and micro USB port
> * Goal: Produce a board design that unlocks all these node features 

### C5.Power measurement ESP32


## D 
### D1. With Spresense Arduino get:
> Real-time by syncing with GPS Clock  
> GPS location  
> Read & Write to SD  
* Goal: Write a script that gives the current time when 't' is typed in the console, GPS ... 'g', read from SD ... 'r %location%', 
Write to SD ... 'w %location%'; !!!Only allow valid memory requests, The system must not crash errors must be raised for any input, also display an error if the GPS data is not yet valid!!! {you might want to make use of the LEDs for debugging}

### D2. LTE-M 
**!!!We pay per day so it might only be worth on Block 3 {requires the understanding of the consequence of deactivating the sim card}!!!**
> Configure and enable the sim card to communicate with sora.com 
> understand how to activate and the consequence of deactivating a card (based on the conclusion form above )
* Goal send a "Hello World to Sora.com" (optional send a small data set to test the tools available to us on the sora.com portal)


lastest updates:
D2,B4,A4,C5
otherwise, work toward the presentation
