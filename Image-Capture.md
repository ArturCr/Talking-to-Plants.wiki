# A. Image Capture
The location of this subsystem within the overall system is shown here:
![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/2d0c4523-ad88-42b6-937a-647e19f4b3b0)

Subsystem   Related | Summary
-- | --
[Aims](https://github.com/ArturCr/Talking-to-Plants/wiki) achieved/supported |  Aim 1
[Objectives](https://github.com/ArturCr/Talking-to-Plants/wiki) achieved/supported |  Objective 2, Objective 3, Objective 4, Objective 5
Software-based or Hardware-based |  Software and Hardware
Programming   Languages | MicroPython [docs](https://docs.openmv.io/)
Code References | [Production code](https://github.com/ArturCr/Talking-to-Plants/blob/main/Open%20MV%20Camera/Production_CODE/code_integration12.py)
Frameworks/ Environments | [OpenMV IDE v2.9.7](https://openmv.io/pages/download)
Hardware used | [OpenMV H7](https://openmv.io/products/openmv-cam-h7) ([STM32H7](https://www.st.com/en/microcontrollers-microprocessors/stm32h7-series.html) microcontroller, [global shutter camera module](https://openmv.io/products/global-shutter-camera-module), LED Driver, [150283DS73103](150283DS73103))
Connections to other Subsystems | It captures and converts the plant’s low-level fluorescence emissions into a signal for further processing. Captured data is then handled by the Processing and Compression Subsystem and transmitted over the network for cloud storage. 
Other components | Planar diffuser, [filter to isolate fluorescence signal from ambient light](https://www.chroma.com/products/parts/at690-50m)

## 1. OpenMV H7
### Hardware
This camera is responsible for capturing snapshots of the state of the leaf and controls the light pattern by varying voltage for the LED Driver. It gets images from the camera, transforms them for easy storage and transmission.

![image](https://user-images.githubusercontent.com/35133970/216777765-5eec0331-4481-47c5-b343-99df252d986f.png)

To isolate the fluorescence reaction the filter that comes with this module is removed (["The standard lens that ships with your OpenMV Cam has a 650nm IR cut filter that blocks IR light"](https://openmv.io/collections/lenses/products/ir-lens)) and a new [filter](https://www.chroma.com/products/parts/at690-50m) is used.

Pictures of the pins in use below:
{pictures}

Camera communicates with the IoT subsystem - i.e. the ESP32 -  via UART.

### Software
Code for [Openmv H7 R2](https://openmv.io/products/openmv-cam-h7-r2) camera is developed in [OpenMV IDE v2.9.7](https://openmv.io/pages/download) and coded in MicroPython [docs](https://docs.openmv.io/)

## 2. LED Lights
[The LEDs](https://www.mouser.co.uk/datasheet/2/445/150283DS73103-1838914.pdf) have high brightness and emit blue light at 450 nm.

A picture of the LED PCB is below:

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/1f8167b6-389e-4c76-b14a-b762cd7c67cb)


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