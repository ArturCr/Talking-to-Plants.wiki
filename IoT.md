# A. IoT
![IoT](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/3e4ed317-5048-43c7-90ed-3e517c453944)

## 2. Wi-Fi Modules
### [image of ESP32]
The choice of components to achieve Wi-Fi capabilities within the system was the ESP32, due to its low cost and low power consumption. Furthermore, the extensive support provided by Espressif Systems with its built-in mesh capabilities and large community base of hardware abstraction layers make it an ideal choice.


## 3. Main brain ( Spresense )
### [ image of Spresense]
The brains of each node should be able to have GPS capabilities for easy location of nodes, ability to have accurate clock timing for precise initialisation of image capture, and low power image processing capabilities for on-node battery operated processing. All this makes the new Sony Spresense the perfect candidate for this role.

## 4. Software Choices
### [ Image of Software Flowchart ]
Low power consumption is the essential within the system as it is battery operated and meant to be deployed on the field for extended periods of time.

### Data Packet
To achieve transmission of large images through the entire network, the images have to be split into multiple data packets due to the memory limitation of the hardware in the system.
![Picture 1](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/0a6ac0fd-0edc-4558-8d89-439cb3090f00)

### Generation of Message
As the mesh network system & HTTP requests are limited to String messages, the image data packet has to be converted into String format, to preserve the data and avoid corruption of data, the image data is converted from Char values into a Hex String to be sent.

### Handling Information between the Mesh Network
Callback functions from the Painless Mesh library was utilised to allow back-propagation of information from the website and image received status.

### Support for multiple image capture
Use of "utime.sleep()" function, this was deemed sufficient as the error introduced is insignificant with respect to the long exposure time of 0.15 seconds used for a single image capture.
