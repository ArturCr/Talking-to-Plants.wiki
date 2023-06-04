# Interfaces
# System Diagram
![image](https://user-images.githubusercontent.com/35133970/216774401-2ba758e5-5533-4852-a4e2-e17d91058ee5.png)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/c30a1d57-587d-4ab0-946c-2953866b5449)


Date | 07/11/2022
-- | --
1 | OPENMV H7 (Camera)
2 | 150283DS73103 (LED)
3 | RP2040 + DAC + N-MOSFET
4 | Sony Spresence + Extension board
5 | ESP32
6 | Sony Spresence + LTE-M module
7 (cloud) | [Provider unclear]
8 | [Part of 4]
9 | Battery + Power management system (battery charger + protection + Buck-Boost converter) 

#4 already connected to 8 internally

# System Parameters and Specific Values [Might be outdated]

Parameter | Expected/Assumed Values | Measured Values
-- | -- | --
LED's number and intensity | 1,3 or 4 blue light 450nm wavelength that evenly iluminate a section of the plant | -
Complex Wave Actinic Light Excitation | minimum 2 frequency components, largest being 0.1HZ | - 
Image Capture | 1/s, during peak on sinewave of the light | - 
Full Image Resolution | 2 megapixels ? | - 
Sony Spresense | RAM of 1.5 MB and Flash Memory of 8 MB to be assisted by 32 GB SD card | - 
Operating Temperature Extension Board | -10 to 40 degrees Celsius | - 
Image to be processed | size 10x10, on the section evenly illuminated by the LEDs | - 
Compressed Image | to be sent within mesh network and to cloud – 10/100 GB of data | -
Number of Images and Timing | Total 5 sets of 100 images, each set at a different frequency, over a 30min period | -
LED Characterisation | Minimum 0.6 spatial uniformity | -
Mesh Network of Five ESP32 |  max throughput speed of 2KB/s, operating distance within 1km | max throughput speed 10KB/s + max message size 6KB/s
Wi-Fi Range | 40-50m
GPS Accuracy | Within 5 meters | - 
Power Consumption | 6.41 W (outdated value) | - 
PCB's | For LED'S, Camera and ESP32
Protection | electrical components housed in a Polycarbonate Enclosure with IP68 rating level if protection  

Most of the Expected Values are a result of the current research and in the end might not be relevant to the project.
By progressing with building the sub-system, more values will be added, measured and clarified.


# SubSystems:
## [A. Image Capture](https://github.com/ArturCr/Talking-to-Plants/wiki/Image-Capture)
## [B. Processing and Compression](https://github.com/ArturCr/Talking-to-Plants/wiki/Processing-and-Compression)
## [C. IoT](https://github.com/ArturCr/Talking-to-Plants/wiki/IoT)
## [D. Gateway](https://github.com/ArturCr/Talking-to-Plants/wiki/Gateway)
## [E. Cloud](https://github.com/ArturCr/Talking-to-Plants/wiki/Cloud)
## [F. Recovery](https://github.com/ArturCr/Talking-to-Plants/wiki/Recovery)
## [G. Power Management](https://github.com/ArturCr/Talking-to-Plants/wiki/Power-Management)
