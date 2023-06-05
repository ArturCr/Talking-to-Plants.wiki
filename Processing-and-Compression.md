# A. Image Processing and Compression

The location of this subsystem within the overall system is shown here:
![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/36fa403a-4536-48c6-ac71-683e7bd300a6)

Subsystem   Related | Summary
-- | --
[Objectives](https://github.com/ArturCr/Talking-to-Plants/wiki) achieved/supported |  8
Programming   Languages |  MicroPython [docs](https://docs.openmv.io/)
Code References |   
Frameworks/ Environments | [OpenMV IDE v2.9.7](https://openmv.io/pages/download)
Hardware used | [OpenMV H7](https://openmv.io/products/openmv-cam-h7) (on-board [STM32H7](https://www.st.com/en/microcontrollers-microprocessors/stm32h7-series.html) microcontroller)
Connections to other Subsystems | Transforms the data from the Image Capture Subsystem into a format that could be easily transmitted by the IoT Subsystem 


## 1. Image Processing
### [Openmv H7 R2](https://openmv.io/products/openmv-cam-h7-r2)
![image](https://user-images.githubusercontent.com/35133970/216777765-5eec0331-4481-47c5-b343-99df252d986f.png)
To write code to this camera use [OpenMV IDE v2.9.7](https://openmv.io/pages/download) and code in MicroPython [docs](https://docs.openmv.io/)
This camera is responsible for the initial segmentation of Leaf (preprocessing){Reference to code}.
The data then gets transmitted over SPI to the Spresence


A sample image contains areas of interest (which are used for analysis) and background sections which need to be removed before the fluorescnce rsponse to the sinusoidal can be extracted. The spectral signature can be extracted through averaging the reflectance of the area of interest at each band.

A Laplacian of Gaussian (LoG) filter and Otsu Thresholds are employed to perform the segmentation. 

A Laplacian filter is typically applied in combination with a Gaussian filter to smooth the input image, reducing the sensitivity of the Laplacian to noise. The Laplacian filter by itself is very good at highlighting regions of rapid intensity change, which makes it an obvious choice for edge detection applications.

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/adc98a68-9118-4651-815d-d8f10d1f57cb)

In equation (2), x, y and σ have the same meaning as in equation (1).

The LoG segmentation algorithm (as implemented on the OpenMV Camera in MicroPython) has the following steps:
1. Applying the 2D LoG filter to the first captured (greyscale) image and obtaining an edge image;
2. Using Otsu’s Method to compute a threshold "O" for the LoG edge image;
3. Transforming the edge image into a binary image using threshold "O";
4. Detecting zero-crossings (high edge pixels) in the binary image;
5. Using high edge pixels as a mask on the initial greyscale image;
6. Using Otsu’s Method on the image from step 5 to compute a threshold T;
7. Thresholding greyscale image from step 1 with T;
8. Using the derived mask to eliminate redundant background data by applying it at every frame of the data cube;

## 2. Image Compression
