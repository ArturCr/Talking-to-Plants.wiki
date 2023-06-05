# A. Image Processing and Compression
![image](https://github.com/ArturCr/Talking-to-Plants/assets/55638247/36fa403a-4536-48c6-ac71-683e7bd300a6)

## 1. Image Processing
### [Openmv H7 R2](https://openmv.io/products/openmv-cam-h7-r2)
![image](https://user-images.githubusercontent.com/35133970/216777765-5eec0331-4481-47c5-b343-99df252d986f.png)
To Write code to this camera use [OpenMV IDE v2.9.7](https://openmv.io/pages/download) and code in MicroPython [docs](https://docs.openmv.io/)
This camera will be responsible for the initial segmentation of Leaf (preprocessing){Reference to code}.
To isolate the fluorescence reaction the filter from the factory will need to be removed (["The standard lens that ships with your OpenMV Cam has a 650nm IR cut filter that blocks IR light"](https://openmv.io/collections/lenses/products/ir-lens)) and a new filter will be used {filter reference missing}
The data then gets transmitted over SPI to the Spresence

## 2. Image Compression
