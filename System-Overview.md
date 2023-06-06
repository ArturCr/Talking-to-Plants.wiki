# System Overview

The node structure of the system can be seen below, along with the expanded view of the node,

![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/e97608dd-b69e-4139-90a5-473d142dee04)

![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/710f20fc-4a16-4bfd-8ec6-a76da33796a1)

Firstly, the LEDs illuminate the plant causing it to fluoresce light of a different wavelength. This light is then captured by the camera where the images are taken in greyscale and then stored. After this, segmentation and compression are performed on the image to reduce the amount of data being transmitted, increasing image throughput. When this processing has been performed, the images are transmitted to the ESP32 nodes, via serial communication. These ESP32s form the Wi-Fi mesh network that allows for the wireless transmission of data to the gateway node, which is then used to transmit data to the cloud. Here, databases are used to store the images before they are further processed and displayed on the website. Two methods were developed to send data to the cloud, either Wi-Fi or LTE-M; these options are provided as it allows for flexibility for the user. The Figure below shows a block diagram of the system in more detail, with the associated components chosen for the final iteration of the device. On the right-hand side of the Figure, the two methods for upload to the cloud can be seen: LTE-M and Wi-Fi.

![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/9675aea8-7767-4663-8964-ae70f1f09a0c)
 

