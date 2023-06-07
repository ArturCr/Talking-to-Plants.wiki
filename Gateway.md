The gateway forms the connection between the website and the IoT subsystem. The data is received from the mesh network and then sent to the Cloud, where further data handling is performed. 

The system is designed to work over the LTE-M network protocol, utilising Sony's LTE Extension board. Challanges optaining SIM-cards from Sony's trusted operating through the Uni resulted in using a 1nce SIM-card, it is able to connect to the server.

However, the Sony Spresense has been substituted  with an ESP32 module to form connection via Wi-Fi. While Wi-Fi can not be assumed to work over the plantation environment, it has been utilised to to development issues.

<img width="643" alt="image" src="https://github.com/ArturCr/Talking-to-Plants/assets/60289997/a3b33f47-cc87-46d0-be8c-d8556891ace6">


## Software
The code used can be found [here](https://github.com/ArturCr/Talking-to-Plants/tree/main/ESP32%20-%20Gateway)
![IMG_9987](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/bd689ff9-e7d0-459c-8a9e-55de556f0c1b)

## Testing
To test that this subsystem worked as intended, one key test was performed. Here, the ESP32 would be connected to a Wi-Fi network where it would then POST data to a database hosted locally. Each message sent by the ESP32 would contain two values: A key value, that was constant, and an integer, whose value was incremented for every message. This incrementing integer allowed for the confirmation of every received message, and its correct handling in the server-side. This ensured that no messages were missed; in the final system this loss leads directly to loss of image data.

![image](https://github.com/ArturCr/Talking-to-Plants/assets/35133970/d65c454c-eb72-48e9-a45d-daef873588bc)

MySQL table showing snippet of data entries