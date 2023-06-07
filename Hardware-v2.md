# Communication Diagram
![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/1cda758e-13b9-40d3-a53a-b3aabd337a4f)

Also the battery interfaces to the node components through the motherboard so it would be nice to add a "battery" box in the diagram; rename "LEDs" to "Leds & diffuser" maybe add a separate box between LEDs and Plant}

## Complete node CAD
... [Missing updated Image] ...

## Image Capture
![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/2c9c18a7-88a8-45c9-a347-dde8339495b2)

| Subsystem Element | Requirements | More information
| ---- | ---- | ---- |
Camera | Global Shutter Module |  [Datasheet sensor](https://cdn.shopify.com/s/files/1/0803/9211/files/MT9V034.PDF?16766726301665544870) \| [Datasheet lens](https://openmv.io/collections/lenses/products/ir-lens)
LEDs | High Brightness Blue Light 450 nm | [LED PCB](https://github.com/ArturCr/Talking-to-Plants/wiki/Hardware-v2#led-pcb) using [LED Datasheet](https://www.mouser.co.uk/datasheet/2/445/150283DS73103-1838914.pdf)
Filter | 700 nm cut-off |  [Link](https://www.chroma.com/products/parts/at690-50m)
LED Driver | Variable current supply | [LED driver PCB](https://github.com/ArturCr/Talking-to-Plants/wiki/Hardware-v2/_edit#led-driver)
Microcontrollers | Control LED Driver as well as Manipulate, store, and transfer camera data | [Datasheet base](https://cdn.sparkfun.com/assets/a/3/f/d/9/OpenMV-H7_Datasheet.pdf)
diffuser | ... | ...

### CAD
...

### PCBs
#### LED PCB
![Screenshot 2023-06-06 163853](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/79aaec85-782e-465b-8550-64ba2086e6e6)

Link to the folder with the file: [here](https://livemanchesterac-my.sharepoint.com/:f:/g/personal/bruce_grieve_manchester_ac_uk/EtO2HKqGODREn0TCzM4iLbABc0yiSV4-nw46-ebkyLBJdA?e=gtgN5L)

#### LED Driver
![Screenshot 2023-06-06 165558](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/8893ef6b-a919-4391-bbd7-34d016d7d842)

Link to the folder with the file: [here](https://livemanchesterac-my.sharepoint.com/:f:/g/personal/bruce_grieve_manchester_ac_uk/EtWchE1P0ppNtlr22cHRt8MBS4TcHyD--sO0b-AVSyIa6Q?e=w8GbTY)



## Motherboard & Power
![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/526ff505-0afd-4c9d-b4c9-bf9cf51700f6)

| Subsystem Element | Requirements | More information
| ---- | ---- | ---- |
| ESP32 | mesh network capabilities | [Datasheet](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-huzzah32-esp32-feather.pdf)
| Spresense | local data processing and GPS clock timing | Main board + Extension board [Datasheet](https://developer.sony.com/develop/spresense/specifications)
| Battery | ... | [Datasheet](https://docs.rs-online.com/c5ff/A700000008754101.pdf)

### PCBs
#### Motherboard PCB
![Screenshot 2023-06-06 164258](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/dee2afc3-a076-4f1e-adae-365266357967)

Link to the folder with the files: [here](https://livemanchesterac-my.sharepoint.com/:f:/g/personal/bruce_grieve_manchester_ac_uk/Er5J8AdlhN1OjsD6wZZKbZoBtvr_jvU5hIdf-4NMG4jSpw?e=4DMeh2)


## Gateway (Wi-Fi)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/5b67d7c7-96b5-4b91-8ab1-c5722fef6048)

| Subsystem Element | Requirements | More information
| ---- | ---- | ---- |
| ESP32 | mesh network capabilities & interface with WAP (wireless access point)| [Datasheet](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-huzzah32-esp32-feather.pdf)

### PCBs
#### Gateway PCB
![Screenshot 2023-06-06 164625](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/7252e3bd-0611-4932-bbe3-6c9e9ffc6a8a)

Link to the folder with the files: [here](https://livemanchesterac-my.sharepoint.com/:f:/g/personal/bruce_grieve_manchester_ac_uk/EpBa4yYBcw9CgyU6qX11aogBjnMdwT3OcohyBjjSJQGl8Q?e=I2frU0)


## Gateway (LTE-M)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/a1e1379f-9786-43b2-9441-248a8e905ec1)

| Subsystem Element | Requirements | More information
| ---- | ---- | ---- |
| ESP32 | mesh network capabilities & interface with WAP (wireless access point)| [Datasheet](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-huzzah32-esp32-feather.pdf)
| Spresence | LTE-M capabilities | Main board + LTE extension board [Datasheet](https://developer.sony.com/develop/spresense/specifications)

## Miscellaneous Items

| Subsystem Element | Requirements | More information
| ---- | ---- | ---- |
| Ethernet cable |
| LTE-M card and plan |
| Node box |
| Gateway box |
| Power supplies | 