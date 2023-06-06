# A. Image Processing and Compression

The location of this subsystem within the overall system is shown here:
[image showing just cloud blue]

Subsystem   Related | Summary
-- | --
[Objectives](https://github.com/ArturCr/Talking-to-Plants/wiki) achieved/supported |  7 and 9
Software-based or Hardware-based |  Software
Programming   Languages | HTML, PHP, JavaScript, CSS
Code References | [Reference]
Framework| Bootstrap 5, jQuery
Hardware used | 
Connections to other Subsystems |Either receives data from, or sends headers to, the IoT sub-system via the gateway node. This gateway uses Wi-Fi to communicate with the cloud, downloading/uploading data to a MySQL table as required. 

# Software

## 1. Front-end
### [AdminLTE Modular Design](https://openmv.io/products/openmv-cam-h7-r2)
[image]




![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/adc98a68-9118-4651-815d-d8f10d1f57cb)

In the equation above x and y are the coordinates of the pixel in the image, σ stands for standard deviation of the Gaussian distribution and determines the degree of the smoothing.

The LoG segmentation algorithm (as implemented on the OpenMV Camera in MicroPython) is integrated in the [production code](https://github.com/ArturCr/Talking-to-Plants/blob/main/Open%20MV%20Camera/Production_CODE/code_integration12.py) and has the following steps:




## 2. Back-end