# IoT
![IoT](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/3e4ed317-5048-43c7-90ed-3e517c453944)

## Wi-Fi Modules
### ![esp32](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/fb345931-e8bf-4bf9-a123-9aa7b2a1c43b)

The choice of components to achieve Wi-Fi capabilities within the system was the ESP32, due to its low cost and low power consumption. Furthermore, the extensive support provided by Espressif Systems with its built-in mesh capabilities and large community base of hardware abstraction layers make it an ideal choice.


## Main brain ( Spresense )
### ![Spresense-main-LTE-HDR-camera](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/b0ad7384-ce5b-44da-9b1e-4abdf049c2fd)

The brains of each node should be able to have GPS capabilities for easy location of nodes, ability to have accurate clock timing for precise initialisation of image capture, and low power image processing capabilities for on-node battery operated processing. All this makes the new Sony Spresense the perfect candidate for this role.

## Software Choices
### ![esp32_new-3](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/766bbbc9-ea31-4237-8001-0b005024e457)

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

## Redundancy considerations
### Parity Bit
![Picture 3](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/4ec726fc-6e08-4d0d-8eec-9be373f95cd0)

For UART, the use of an Even parity was done to account for bit flips within the UART transmission.

### Cyclic Redundancy Check
Cyclic Redundancy Check Code was generated based off the IEEE802.3 CRC32 standard, which is a 32 bit code generated for each data packet. 
A lookup table was made to reduce the need for re-computation of the 32-bit value for each data packet. 

## Testing
### Network Throughput Capacity
Tested to be able to do 43 kB/s with packet sizes of 6kB
![Picture 4](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/da12ea29-7899-4642-9dbc-bc66f6f73e62)

### Distance Coverage
![packetdrop](https://github.com/ArturCr/Talking-to-Plants/assets/60289997/5c5c514f-8f74-463f-bf58-35ef00fd60c5)

Tested to have a maximum range of 20m to achieve a stable connection with a packet drop rate of 6%.