# A. Image Processing and Compression

The location of this subsystem within the overall system is shown here:
[image showing just cloud blue]

Subsystem   Related | Summary
-- | --
[Objectives](https://github.com/ArturCr/Talking-to-Plants/wiki) achieved/supported |  7 and 9
Software-based or Hardware-based |  Software
Programming   Languages | HTML, PHP, JavaScript, CSS
Code References | [Reference]
Framework| Bootstrap 5, jQuery
Hardware used | 
Connections to other Subsystems |Either receives data from, or sends headers to, the IoT sub-system via the gateway node. This gateway uses Wi-Fi to communicate with the cloud, downloading/uploading data to a MySQL table as required. 

# Software

## 1. Front-end
### [AdminLTE Modular Design](https://adminlte.io/)

The free bootstrap admin template provides various input and page designs, that have been used for this website. This inlcudes designs for sliders, drop-downs, buttons, and calendars, all used for query modification used within tables.

Firstly, there is a landing page explaining motivations of project. Following this, a log-in page is used to encrypt sensitive leaf image data. Past this, there are 4 separate pages:

-Dashboard <br>
-View Team <br>
-Schedule Data Capture <br>
-Gallery <br>

#### Dashboard
Here, the user is given an overview of key image capture statistics. The key statistics shown include the number of planned transmissions for the day, (headers to be sent from the website to the IoT network), number of completed transmissions, and total number of leaf images stored in the gallery/ SQL database.









## 2. Back-end