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

A more in depth diagram showing the arrangement and communication between components is shown below:
![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/7268f2e9-82b6-4b26-9482-e429f67fd1e3)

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

Data path for images in the system is shown below: 
![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/e1e86e11-63ba-4598-999c-04df22d3c013)

During the first clock cycles, the sinusoidal pattern used to oscillate the LEDs is calculated and moved into a lookup table in a Direct Memory Access (DMA) buffer, a section of memory that can swiftly interact with peripherals such as the LED Driver, with minimal or no CPU support.


The LED Driver receives the control signals from an external 12 bit-DAC found on the camera module, beginning the oscillations of LEDs - for at least three complete cycles - after which the device starts the image capture process.


CPU prioritises the capturing of images at regular intervals, followed by their subsequent labelling and SD storage. The device can store data on the SD card until the network connection or power is restored. 

Once the capture process is over, data is passed on to the Processing and Compression Subsystem which segments the images in batches.

## 2. LED Lights
[The LEDs](https://www.mouser.co.uk/datasheet/2/445/150283DS73103-1838914.pdf) have high brightness and emit blue light at 450 nm.

A picture of the LED PCB is below:

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/fc1c16bf-1174-4f47-bf12-779c3e72eb87)


Problems:
* Inconsistent distances between LEDS during tests with multiple initial design PCBS (images below) -> addressed by multi-LED designs with Simulation optimisation for even lighting.

* Any test with greater than 100mA power lead to smoke/melted solder -> use Aluminum PCBs

* Diffuser can be bottom-lit or side-lit - the low light levels achieved by side-lighting with a linear array of LEDs had the team discard that option.

A guide for running the simulations can be found here {reference}.

## 3. LED Driver

SMFI technique requires variable current over time to sinusoidally modulate the LEDs. The LED Driver receives the control signals from an external 12 bit-DAC on the camera module. The maximum current value delivered to the one LED is 33 mA.

Design of the LED Driver is shown below:

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/a083a353-6646-490b-89e5-e3256f828d22)

A later version of this PCB can be found under hardware [here](https://github.com/ArturCr/Talking-to-Plants/wiki/Hardware-v2#led-driver)

## Testing
### LED Characterisation Tests

* Initial tests employed an oscilloscope to provide a sinusoidal signal to the LED.
* Variation in light intensity over time was observed but not quantitatively measured in this phase.
* Subsequent tests utilized Zemax OpticStudio software to simulate various LED configurations.
* The goal was to evaluate the configurations' ability to provide uniform illumination and trigger fluorescence on the leaf's surface.
* Configurations with proper uniformity and sufficient light levels were sought.
* Simulations utilized the LED ray file provided by the manufacturer, eliminating the need to model internal components.
* The ray file, along with a spectrum file, allowed for efficient computation of light distribution on the detector.
* An empirical model based on a Gaussian function with a peak at 450 nm and a 20 nm width was used to describe the LED's monochromatic spectrum.
* The tested configurations and their arbitrary values were detailed in Zemax OpticStudio.
* Peak Illuminance (lumens/m²) and Total Power (lumens) were recorded. Peak Illuminance measured the incident light flux density on a surface per unit area. Total Power focused on the quantity of photosynthetic photons impacting the leaf area.

Number of sources | 1, 3 and 4 LEDs
-- | --
Size of detector | 40 x 40 mm
Distance from detector (no   tilt) | 5 to 50 mm in 5 mm increments
Diameters tested for 3 and 4   LEDs | 20 mm, 25 mm and 30 mm

`working distance=focal length×((size of inspected object)/(sensor size)+1)` (1)

* Based on simulations, a configuration of three LEDs with a 25 mm diameter was deemed suitable for the intended application.
* The chosen configuration met the photon flux density (PPFD) requirement of at least 45 µmol/m2/s under laboratory conditions.
* The light was delivered uniformly with the fewest possible LEDs used until a certain threshold (approximately 25 mm from the camera lens) to accommodate power and cost considerations.
* Additional data was required using light-meter equipment and implementing the LED arrangement.
* The GL Spectis 1.0 Touch, a spectral analysis device, was used to perform precise measurements of illumination in Lux and other crucial parameters.
* The device's accuracy was ensured by its cosine corrector for Lux measurements, which equalized radiation flux regardless of the angle of entry, and its dark current compensation for more accurate measurements.
* Three distinct setups were considered to evaluate light quality for the Image Capture Subsystem: line-arrangement of LEDs with diffuser, circular-arrangement of LEDs with and without diffuser.
* The distance between the LEDs and the leaf was varied from 5 to 35 mm in 5 mm increments.
* The camera's working distance of 50 mm was determined based on the focal length and sensor format of the OpenMV H7 Global Shutter Camera.
* The GL Spectis 1.0 Touch was positioned on a level surface to record illumination level in Lux and photosynthetic PPFD value in µmol/m2/s.
* The spectral power distribution of the LEDs was assessed, considering wavelength shift due to operational parameters.
* The measured peak reading of 450.19 nm was considered acceptable within tolerances.
* The values of the measurands were plotted against the distance from the lens.

![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/e9222c12-4157-4117-a936-b78208fd2fc5)

LEDs Zemax OpticStudio simulations - Total Power

![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/4aeb11ce-c64d-4832-8eec-e25037fe89bc)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/6b165e01-bf1e-4f56-8674-42fa9384699a)

Light meter tests: Illumination level (left) and PPFD (right)

* The experiments concluded that a linear combination of three LEDs with a diffuser did not provide sufficient luminance for the application, delivering less than 40 µmol/m2/s.
* Edge-lit techniques were found to be more power-efficient than back-lit techniques but had lower brightness.
* The experiments supported this claim, and the three-LED circular arrangement with a diffuser was chosen as the optimal configuration.
* The values obtained from Zemax OpticStudio were significantly higher than those from the light meter experiments.
* This difference was due to the simulations using the maximum allowed current of 150 mA for the LEDs, while the LED Driver was limited to under 50 mA due to thermal constraints affecting light levels.
* Proper heat sinking could potentially enable the delivery of additional light, as discussed earlier.
* While software simulations provide valuable insights, empirical tests were necessary to account for parameter differences.

### Fluorescence Detection Tests
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/5009ba7a-86a2-4235-bbb3-11d58fc26bd3)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/d5ff4af3-b1b4-4d81-9925-f9bc469f8d67)

Tracking the brightest pixel against time

### Diffuser Hotspots Tests
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/5b1656de-579c-4988-a63a-6c8fe64ac17d)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/69b66571-480f-4723-817c-ff41e0171aae)

Hotspot tests with (left) and without diffuser (right)

![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/a894a3d0-ea27-4f1f-8d3f-839023d20bfd)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/02e049da-1c53-41a9-98da-174001197d2a)


Histograms of system with (left) and without diffuser (right)
