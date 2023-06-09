# Website

Subsystem   Related | Summary
-- | --
[Aims](https://github.com/ArturCr/Talking-to-Plants/wiki/Introduction) achieved/supported |  3
[Objectives](https://github.com/ArturCr/Talking-to-Plants/wiki/Introduction) achieved/supported |  7 and 9
Software-based or Hardware-based |  Software
Programming   Languages | [HTML](https://www.w3schools.com/TAGS/default.asp), [PHP](https://www.php.net/manual/en/), [JavaScript](https://devdocs.io/javascript/), [CSS](https://devdocs.io/css/), [SQL](https://docs.oracle.com/en-us/iaas/mysql-database/doc/getting-started.html)
Code References | [AdminLTE Template](https://adminlte.io/) <br> see handover package for self-contained website folder
Framework| Bootstrap 5, jQuery
Hardware used | N/A
Connections to other Subsystems |Either receives data from, or sends headers to, the IoT sub-system via the gateway node. This gateway uses Wi-Fi to communicate with the cloud, downloading/uploading data to a MySQL table as required. 

# Software

## 1. Hosting Used

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114823683/5fb508e5-cd9c-457f-9d9e-05718f421687)

[StableHost](https://www.stablehost.com/) provided a 99.9% guaranteed uptime, unlimited bandwidth and storage, and daily back-ups. The integrated control panel allows for the integration of mySQL databases with website code, contained within a public_html folder in the **File Manager**. The databases are created using **MySQL Databases** and can be edited through **phpMyAdmin**.



## 2. Front-end
### [AdminLTE Modular Design](https://adminlte.io/)

The free bootstrap admin template provides various input and page designs, that have been used for this website. This includes designs for sliders, drop-downs, buttons, and calendars, all used for query modification used within tables.

Firstly, there is a landing page explaining motivations of project. Following this, a log-in page is used to encrypt sensitive leaf image data. Past this, there are 4 separate pages:

-[Dashboard](https://github.com/ArturCr/Talking-to-Plants/wiki/Website#dashboard) <br>
-[View Team](https://github.com/ArturCr/Talking-to-Plants/wiki/Website#view-team) <br>
-[Schedule Data Capture](https://github.com/ArturCr/Talking-to-Plants/wiki/Website#schedule-data-capture) <br>
-[Gallery](https://github.com/ArturCr/Talking-to-Plants/wiki/Website#gallery)<br>

#### Dashboard
Here, the user is given an overview of key image capture statistics. The key statistics shown include the number of planned transmissions for the day, (headers to be sent from the website to the IoT network), number of completed transmissions, and total number of leaf images stored in the gallery/ SQL database. As well as this, there is a location-based weather widget, showing the pollutant density and air quality, as well as weather forecasts for the week. Finally, there is a carousel showing the last 5 captured images stored in the database, with date-stamps.

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114823683/8952eaa4-dc8f-4bf0-b164-5586e7b0eada)


#### View Team
This simply shows the team, and their images and E-mails.

#### Schedule Data Capture
Using a slider, 3 drop-down buttons, an interactive date-time calendar, and submission button, the user can submit the next header to be sent for future image transmissions. The slider allows the user to enter the number of images to capture, per time period. The 3 drop-down buttons allow the selection of these 3 time periods, between 1 and 10 seconds. The calendar allows for the selection of the date and time of the next run. This date-time is converted to a time difference for which the micro-controller will sleep, until its image run. On a separate tab, the pre-existing schedules are shown, and scheduled runs that have passed are highlighted in purple. 

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114823683/11512745-32c3-4835-90ea-d16c3455f93d)
![image](https://github.com/ArturCr/Talking-to-Plants/assets/114823683/e7a70d6c-2701-4ba7-bd2b-d32f2ddf8f72)

#### Gallery
The user can access all stored leaf image captures, being able to filter results by minimum and maximum time periods, node number, and date. The results table can also be copied, exported to CSV and Excel. It should be noted that the image string is exported here, not the image itself; the user must run these base64 strings through a further program to re-obtain the images. Further processing can then be completed, to obtain data such as false-coloured images and fluorescence graphs.

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114823683/e256e9ee-39aa-406c-911b-6603d333f95f)


## 3. Back-end

PHP is used for all back-end processing. This is used in conjunction with mySQL, in order to retrieve database queries, and then to store these values as set variables to display on the front-end. For example, the dashboard uses.

`$count = $row['COUNT(*)'];` <br>
`$count_planned = $row['COUNT(*)']` <br>
`$count_completed = $row['COUNT(*)']`

For the respective queries generated for total database images, planned runs on the given day, and completed runs on this day.


The image carousel containing the 5 most recent images uses:

`SELECT * FROM WebsiteTest2 ORDER BY DateTime DESC LIMIT 5`

As the stored php string, to be sent to the initial connection to the database **icpkjhat_NodeImages**.

The Gallery also predominantly uses the `SELECT * FROM ... WHERE ...` command, with respect to the custom queries that the user has entered on the front-end, using the node number dropdown, calendar, and time period slider. 

The Schedule Data Capture page stores the user's custom-generated query as a string, and utilises the command:

`INSERT INTO ('a','b','c','d') ... VALUES ($a,$b,$c,$d)`

To store the scheduled run in the **RunFrequency** table of **icpkjhat_NodeImages**.

The following tables are present within the **icpkjhat_NodeImages** MySQL database:

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114823683/08013f0f-c168-410f-a005-a7939f623c6c)

The key tables are as follows:

**InputBuffer** stores incoming image strings, to be later combined by the **Concatenation.php** script present in the public_html directory. 

**NodeIDConversion** Converts incoming ESP's mac addresses to simplified 'Node Numbers', on a first-come first-served basis; it acts as a look-up table where, if a new mac address is entered, the table increments node number by 1 to account for the new device.

**RunFrequency** stores the user entries from the [Schedule Data Capture](https://github.com/ArturCr/Talking-to-Plants/wiki/Website#schedule-data-capture) page, including the 3 time periods (named Frequency1,Frequency2,Frequency3 due to old applications using frequency values instead), an auto-incremented ID to allow the user to delete specific rows from the table, NumImage to store the number of images taken per time period and Time, storing the date-time stamp requested by the user.

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114823683/491a969c-5b38-4b88-b6ca-a91db3c24705)

**users** stores the registered username/E-mail and corresponding password required to pass the initial log-in.

Finally, **WebsiteTest2** contains all captured leaf data:

![image](https://github.com/ArturCr/Talking-to-Plants/assets/114823683/c93891e8-a1ab-464c-8ff1-e63bfde33872)

This includes node number (using the previous **NodeIDConversion** look-up table), DateTime, Frequency (**again representing the updated measure of time period and not direct frequency**), RunNumber (a redundant column) and ImageNumber, which shows which image is being transmitted for a given time-period run. Images are stored as BLOB files, which are output on the [Gallery](https://github.com/ArturCr/Talking-to-Plants/wiki/Website#gallery) using the php commands:

`$hexencodedimg = base64_encode(pack("H*", $row['Image']))` <br><br>
`<img src="data:image/jpeg;base64,<?php echo $hexencodedimg ?>" />`











