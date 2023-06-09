

# Power Management
The system is powered by the RS PRO 3.7V Lithium-Ion 10.4 Ah rechargeable battery. With a total consumption of 9.014 Wh per day, the system can last for 6.27 days. Tables 1, 2 and 3 below show the consumptions of the components that are powered by the battery in the system: the STM32, ESP32, LEDs and LED driver.

Table 1: STM32 and OpenMV Power Draw, 5V input
States | Current Draw (A) | Expected Run Time | Overall power consumption per day (Wh)
-- | -- | -- | --
Image Capture | 0.170 | 10 seconds | 0.0024
Image Transmission | 0.175 | 1 hour | 0.875
Sleep Mode | 0.041 | 23 hours | 4.715

Table 2: ESP32 Power Draw, 5V input

States | Current Draw (A) | Expected Run Time (hours) | Total Power Consumption per day (Wh)
-- | -- | -- | --
Mesh Transmission | 0.143 | 1 | 0.715
Sleep Mode | 0.021 | 23 | 2.42

Table 3: LEDs and LED Driver Power Draw, 3.3V input
States | Current Draw (mA) | Expected Run Time (hours) | Total Power Consumption per day (Wh)
-- | -- | -- | --
Lighting On | 64 | 1 | 0.211
Sleep Mode | 1 | 23 | 0.0759

# Motherboard
Part of the motherboard is the Sony Spresence, which due to it powerful hardware, it is capable of deploying machine learning model, and this later can be developed to make decisions based on the collected data.
The other part of the motherboard is the ESP32, which is used to send the images over Wi-Fi, first through the rest of the nodes (if there are multiple) and then send them to the Gateway.
The battery is connected to the motherboard and it power the system. The camera capture sub-system is powered through the ethernet cable connected to the LED driver and motherboard.
The motherboard and battery are placed in the base box together.
![image](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/24150652-2d7c-49dd-be0c-148b3e4109cb)

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114815988/947b849e-3269-47bb-abc9-7451911e83a4)
Link to the folder with the PCB files: [here](https://livemanchesterac-my.sharepoint.com/:f:/g/personal/bruce_grieve_manchester_ac_uk/Er5J8AdlhN1OjsD6wZZKbZoBtvr_jvU5hIdf-4NMG4jSpw?e=4DMeh2)



