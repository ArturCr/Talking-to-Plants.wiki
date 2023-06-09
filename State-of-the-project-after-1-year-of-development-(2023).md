## Picture
![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/492f0675-e5b9-4f37-ada9-4518690ac6c9)

## Final Cad (exploded)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/46651067/e0b1db84-7d1f-4d0b-8761-4fb7d14cbc8d)

## Aims and Objectives completed so far
* The project shifted focus from delivering a product for farmers to developing a device for plant scientists to prove the viability of a networked SMFI approach.
* Technical achievements include the integration of solar panels and fall detection (incomplete), and the knowledge of node locations within 5m accuracy (not required).
* Aims 1 to 3 were successfully achieved, including stimulating and measuring plant responses, sending data through a network, and displaying data on the website for further analysis.
* Aim 4, testing on Wheat crops, was partially completed due to unforeseen circumstances, leading to tests being conducted on Basil plants instead.
* Most objectives were successfully completed, such as LED characterization, simulations of lighting setups, capturing images, data transmission rate of 46 kB/s, supporting up to 50 nodes, and uploading images to the website via Wi-Fi.
* Some objectives were partially complete or not complete, including compression, further on-cloud processing, reference dataset collection (partially started), battery life of at least 1 week (up to 6.3 days achieved), and analysis of commercial viability and market needs.
* The team's top four finish in the AMBS VFA competition satisfied the objective of analysing the project's commercial viability and market needs.

## System capabilities
* A networked SMFI (Steady-State Multiphase Fluorescence Imaging) based system has been developed, enabling plant excitation, fluorescence signal capture, data processing, and transmission to the cloud.
* The system allows end users to view and analyze the obtained results to determine plant health.
* A custom lighting setup was created, providing successful reception of fluorescence signals, with plans for individual element improvements.
* Testing of a diffuser-based setup showed benefits in light distribution but issues with intensity, which will be addressed in future work.
* Image segmentation has been integrated to improve image throughput and focus on key data for better processing by end users.
* Compression was not integrated into the dataflow yet but is planned for increased throughput.
* The mesh network enables data transmission at rates up to 46 kB/s, surpassing the objective of 5 kB/s, and allows deployment of up to 50 nodes for diverse data collection.
* A Gateway has been developed for data transmission to the cloud via Wi-Fi, with future plans to expand to LTE-M for field integration.
* A website has been created to display results for end users, with future integration of code for on-cloud processing.
* The integration of Spresense into the nodes enables future-proofing of the system for on-node processing, machine learning, and compression.
* Overall, the system has been successfully developed, achieving most of the set aims and objectives. It enables remote and non-invasive monitoring of plant health over long periods and diverse locations.

## Future Work
Integration of Features Already Developed:
* Compression integration on the Spresense platform for increased image throughput capability and reduced power consumption.
* Integration of LTE-M Gateway method for installation in the field and increased flexibility for the end user.

Future Work for Image Capture Subsystem:
* Redesign the lighting setup to include more LEDs in the side lit diffuser setup for better illumination.
* Redesign LED and LED Driver PCBs to supply higher current and increase brightness.
* Introduce autofocus capability to reduce user interaction.
* Replace UART with SPI for improved data throughput (40 Mbps vs. 115200 bps).
* Integrate false colouring and fluorescence tracking code as APIs into the Website for better data understanding.
* Utilize Spresense on the Motherboard for classification using ML models (prioritize reference dataset collection).
* Improve the developed segmentation method by extracting leaf veins and incorporating pre-processing methods.
* Integrate solar panels for power management and increased battery life.
* Implement sleep/wake cycles across microcontrollers for optimized power management.
