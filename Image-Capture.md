# A. Image Capture
![image](https://user-images.githubusercontent.com/35133970/216777550-3af74829-5b2b-4807-890f-962a0a79538a.png)

## 1. Camera
### [Openmv H7 R2](https://openmv.io/products/openmv-cam-h7-r2)
![image](https://user-images.githubusercontent.com/35133970/216777765-5eec0331-4481-47c5-b343-99df252d986f.png)
To Write code to this camera use [OpenMV IDE v2.9.7](https://openmv.io/pages/download) and code in MicroPython [docs](https://docs.openmv.io/)
This camera will be responsible for the initial segmentation of Leaf (preprocessing){Reference to code}.
To isolate the fluorescence reaction the filter from the factory will need to be removed (["The standard lens that ships with your OpenMV Cam has a 650nm IR cut filter that blocks IR light"](https://openmv.io/collections/lenses/products/ir-lens)) and a new filter will be used {filter reference missing}
The data then gets transmitted over SPI to the Spresence

## 2. LED Lights
[150283DS73103](https://www.mouser.co.uk/ProductDetail/Wurth-Elektronik/150283DS73103?qs=GedFDFLaBXFC8uVfOF%252Bhgw%3D%3D)
[Datasheet](https://www.mouser.co.uk/datasheet/2/445/150283DS73103-1838914.pdf)

First PCB made for test:

Schematic:

![image](https://user-images.githubusercontent.com/114815988/204572331-178182d1-355f-426e-9adb-9b2f52a8e14a.png)

3D view:

![image](https://user-images.githubusercontent.com/114815988/204572954-8ae50c9c-0930-452e-bb9e-442532d7da68.png)


Problems:
* Inconsistent distances between LEDS during tests with multiple PCBS -> addressed by multi-LED designs with Simulation optimisation for even lighting {Link to lighting tests missing}
* Any test with greater than 100mA of power lead to smoke/melted solder -> use Aluminum PCBs

Second iteration 3 LED ring:
...

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/352b606c-b497-42bf-91c6-15b051b026c6)

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/e9aac3bd-413f-41ba-ad12-1cf7efa53bd0)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/47681d6b-d13d-47bd-977d-fd3bc9f5dd6f)



## 3. LED Driver and Cam Trigger
Schematic:

![Schematic_LED Driver_2023-02-04](https://user-images.githubusercontent.com/35133970/216779939-ded4ca0e-fe27-43f5-8c1a-4bf86cc2194f.png)

3D view:

![LED_DRIVER_3D_model](https://user-images.githubusercontent.com/35133970/216779943-ce47960d-8723-4cdd-b1fc-1e55477a927b.PNG)


## 4. Spresence
Moving files to the Spresence board will be done over SPI and will be initiated by the Spresence
{Wiring diagram}