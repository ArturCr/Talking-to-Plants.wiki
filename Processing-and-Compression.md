# A. Image Processing and Compression

The location of this subsystem within the overall system is shown here:
![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/36fa403a-4536-48c6-ac71-683e7bd300a6)

Subsystem   Related | Summary
-- | --
[Objectives](https://github.com/ArturCr/Talking-to-Plants/wiki) achieved/supported |  8
Software-based or Hardware-based |  Software
Programming   Languages | MicroPython [docs](https://docs.openmv.io/)
Code References | [Production code](https://github.com/ArturCr/Talking-to-Plants/blob/main/Open%20MV%20Camera/Production_CODE/code_integration12.py)
Frameworks/ Environments | [OpenMV IDE v2.9.7](https://openmv.io/pages/download)
Hardware used | [OpenMV H7](https://openmv.io/products/openmv-cam-h7) (on-board [STM32H7](https://www.st.com/en/microcontrollers-microprocessors/stm32h7-series.html) microcontroller)
Connections to other Subsystems | Segments the leaf data from the Image Capture Subsystem into a format that could be easily transmitted by the IoT Subsystem. Segmented leaf data is sent to the IoT Subsystem through UART. 


# Software

## 1. Image Processing
### [Openmv H7 R2](https://openmv.io/products/openmv-cam-h7-r2)
![image](https://user-images.githubusercontent.com/35133970/216777765-5eec0331-4481-47c5-b343-99df252d986f.png)


A sample image contains areas of interest (which are used for analysis) and background sections which need to be removed for reduction in image size, and increased throughputbefore. The background also needs to be removed so that the fluorescence response to the modulated LED light can be extracted. 

A Laplacian of Gaussian (LoG) filter and Otsu Thresholds are employed to perform the segmentation. 

The Laplacian filter is good at highlighting regions of rapid intensity change, which makes it an obvious choice for edge detection applications. A Laplacian filter is typically applied in combination with a Gaussian filter to smooth the input image, reducing the sensitivity of the Laplacian to noise. 

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/adc98a68-9118-4651-815d-d8f10d1f57cb)

In the equation above x and y are the coordinates of the pixel in the image, σ stands for standard deviation of the Gaussian distribution and determines the degree of the smoothing.

The LoG segmentation algorithm (as implemented on the OpenMV Camera in MicroPython) is integrated in the [production code](https://github.com/ArturCr/Talking-to-Plants/blob/main/Open%20MV%20Camera/Production_CODE/code_integration12.py) and has the following steps:
1. Applying the 2D LoG filter to the first captured greyscale image;

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/49e11b3e-9682-408b-9e2d-897836cd682c)

2. Using Otsu’s Method to compute a threshold "O" for the LoG edge image and transforming the edge image into a binary image using threshold "O" - a mask gets created with edge pixels set to high;

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/3f7ab171-60f4-46b9-8d7f-097004b03b5b)

3. Perform morphological operation such as dilation and erosion to refine the retained edges in the mask then using this mask on the initial greyscale image;

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/f648373f-14be-4055-970c-e97d9f9e116f)

4. Using Otsu’s Method on the image from step 3 to compute a threshold T;

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/033d6866-e5af-4adf-89cb-191cc33403ef)

5. Thresholding greyscale image from step 1 with T;

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/04795b9c-3ff1-464f-b559-51ae1caec482)

6. Using the derived mask to eliminate redundant background data by applying it at every frame of the data cube;

![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/fc7daf06-f369-47f9-a8ae-fb336489c0c3)

Results from this segmentation technique can be seen below for basil and parsley leaves:
![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/5f28bb21-5e46-44a3-b83f-fd8a7d863316)

## 2. Image Compression

Compression is crucial for this project to minimize bandwidth usage when sending information through the mesh network and to the cloud. There are two main groups of compression methods: lossy and lossless. In this case, lossless compression is necessary for accurate analysis of measurement data. The OpenMV H7 board uses a JPEG circuit for lossy compression, but it's set to 100% compression ratio, meaning no compression is applied. Therefore, two algorithms, LZSS and DEFLATE, were considered for compression. DEFLATE has a higher compression ratio of up to 1032:1, but it's more computationally demanding and complex than LZSS, which achieves a 3:1 compression ratio. Both algorithms can be implemented using available libraries.

LZSS and DEFLATE code was implemented in micropython so that it can also be integrated into the website. [Code for compression](https://github.com/ArturCr/Talking-to-Plants/blob/main/Compression)

The code will be integrated into the final device during future work.