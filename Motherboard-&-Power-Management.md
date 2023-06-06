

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
