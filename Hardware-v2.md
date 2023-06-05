# Communication Diagram
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/c1e5fc63-e461-4a3f-88cb-1e21c1d11830) {low rez @Sam; also the battery interfaces to the node components through the motherboard so it would be nice to add a "battery" box in the diagram; rename "LEDs" to "Leds & diffuser" maybe add a separate box between LEDs and Plant}

## Complete node CAD
... [Missing updated Image] ...

## Image Capture
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/2e6f318c-21a7-45e3-832c-9fbbe159c48a) {low rez @Sam}

| Subsystem Element | Requirements | More information
| ---- | ---- | ---- |
Camera | Global Shutter Module |  [Datasheet sensor](https://cdn.shopify.com/s/files/1/0803/9211/files/MT9V034.PDF?16766726301665544870) \| [Datasheet lens](https://openmv.io/collections/lenses/products/ir-lens)
LEDs | High Brightness Blue Light 450 nm | [Datasheet](https://www.mouser.co.uk/datasheet/2/445/150283DS73103-1838914.pdf)
Filter | 700 nm cut-off |  ... {@Flavia}
LED Driver | Variable current supply | ...
Microcontrollers | Control LED Driver as well as Manipulate, store, and transfer camera data | [Datasheet base](https://cdn.sparkfun.com/assets/a/3/f/d/9/OpenMV-H7_Datasheet.pdf)

![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/0e7173b1-0844-4ea5-8d31-2c9dd883458e) {low rez @Artur}

... diffuser ...

### CAD
...

### PCBs
...


## Motherboard & Power
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/a6223094-003a-45c5-89c3-c8ebd0a898ea) {low rez @Sam}

| Subsystem Element | Requirements | More information
| ---- | ---- | ---- |
| ESP32 | mesh network capabilities | [Datasheet](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-huzzah32-esp32-feather.pdf)
| Spresense | local data processing and GPS clock timing | Main board + Extension board [Datasheet](https://developer.sony.com/develop/spresense/specifications)
| Battery | ... | [Datasheet](https://docs.rs-online.com/c5ff/A700000008754101.pdf)

### PCBs
...


## Gateway (Wi-Fi)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/71ff3954-f624-430b-b9f7-6d3325e49f2e) {low rez @Sam}

| Subsystem Element | Requirements | More information
| ---- | ---- | ---- |
| ESP32 | mesh network capabilities & interface with WAP (wireless access point)| [Datasheet](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-huzzah32-esp32-feather.pdf)

### PCBs
...

## Gateway (LTE-M)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/99823bf6-f6fa-41dd-a102-042926fac794) {low rez @Sam}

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