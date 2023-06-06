# Projects using Sony Spresense (linux)
> ## Installation 
## 1. Linux (Ubuntu 16.04 or later)
### 1.1 Version
The project currently utilises SDKv2.3. The difference between earlier versions is when running the following command **after** installation, follow the [git](https://github.com/sonydevworld/spresense) for more!

```rb
$ arm-none-eabi-gcc -v
```

| SDK version          | GNU Arm Toolchain version          |
| -------------------  |:----------------------------------:|
| SDKv2.3 or later     | gcc-arm-none-eabi-9-2019-q4-major  |
| SDK v2.2 or earlier  | gcc-arm-none-eabi-7-2018-q2-update |




### 1.2 Download and Installation
Notice: These instructions are referenced from Sony's [detailed guide](https://developer.sony.com/develop/spresense/docs/sdk_set_up_en.html) for installing SDK. Ensure you have an ethernet or Wi-Fi connection using (wpa_supplicant/dhcpcd or equivalent) setup. 
* First, you will first need some packages using Debians' Advanced Packaging Tool (apt) command:
```rb
$ sudo apt install screen git wget
```

| Package  | Description                           |
|:--------:|:-------------------------------------:|
| screen   | Display Nutt-Shell command-line       |
| git      | Cloning from Spresense git repository |
| wget     | Downloading additional files          |

* Next, download Spresense Development Tools
```rb
$ wget https://raw.githubusercontent.com/sonydevworld/spresense/master/install-tools.sh
$ bash install-tools.sh
```
* Clone the Spresense SDK with submodule. The `recursive` option ensures all subdirectories are copied.
```rb
$ git clone --recursive https://github.com/sonydevworld/spresense.git
```



### 1.3.1 Pre-requisites
* Before coding with the Spresense, run the code below to activate all installed tools.
```rb
$ source ~/spresenseenv/setup
```
* Next, connect the Spresense to your device via USB and allow for the `<user>` to join the `dialout` group which permits full and direct access to serial ports.
```rb
$ sudo usermod -a -G dialout <user-name>
```
  
* To ensure the USB connection, determine the tty (teletype) directory used. The example below uses `/dev/ttyUSB0`
```rb
$ dmesg | grep "cp21.*attached"
[12220.625979] usb 1-1: cp210x converter now attached to ttyUSB0
```
* So for the next command, to  `/dev/ttyUSB0`



### 1.3.2 Bootloader Download
* Finally, download the bootloader for the Spresense. This will first require cd (changing directory) to `~/spresense/sdk` and trying to set the initial config for the Spresense board
```rb
$ cd spresense/sdk
$ tools/config.py examples/hello
```
* The error message `WARNING: New loader vX.Y.Z is required, please download and install.` would provide a link to download the bootloader. Save this into your `~/Downloads` folder.

* Flash the bootloader into your Spresense board, and then try the example program again!
```rb
$ tools/flash.sh -e <<Downloaded zip file>>
$ tools/flash.sh -l /home/user/spresense/firmware/spresense -c /dev/ttyUSB0
```

### 1.4 Example Programs
* Example programs are stored within `~/spresense/sdk/apps/examples`. Try setting the config for the Spresense board again.
```rb
$ tools/config.py examples/hello
$ make
```
* The above will produce an `nuttx.spk` file that can be flashed into the Spresense. The output can be displayed using the `screen` command with the USB directory and at a 115200 baud rate
```rb
$ tools/flash.sh -c /dev/ttyUSB0 nuttx.spk
$ screen /dev/ttyUSB0 115200
```
* Clean configs and rerun `nuttx.spk` with other examples!
```rb
$ make clean
```
> ## Spresense Coding
## 2.1 Examples
Two forms of examples exist in the current [git](https://github.com/sonydevworld/spresense) repository: 

| Directory                     | Description                      |
|:-----------------------------:|:--------------------------------:|
| ~/spresense/examples          | examples in the Spresense SDK    |
| ~/spresense/sdk/apps/examples | original NuttX applications      |

* All predefined predefined configurations (defconfig) can be listed using, and more than one defconfig may be built:
```rb
$ tools/config.py -l
$ tools/config.py device/sdcard feature/wifi
```

### 2.1.1 SDK Menu Config
* To edit configs from the NuttX/x86_64 Configuration, enter:
```rb
$ tools/config.py -m
```
* Proceed to `Applucation Configurations` and then `Spresense SDK`
> **_NOTE:_**  NuttX may need to be [configured](https://nuttx.apache.org/docs/latest/quickstart/compiling.html) for the Spresense board


## 2.2 RTC (real-time clock) & Power-Modes
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/alarm
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200
```
* To wake up the Spresence when in [Deep Sleep](https://developer.sony.com/develop/spresense/docs/sdk_developer_guide_en.html#_sleep_mode) mode: set an alarm with enough time, and put the Spresense to the given mode shown below:

| Mode          | Description       | Command       |
|:-------------:|:-----------------:|:-------------:|
| Deep Sleep    | #PLEASE INSERT    | poweroff      |
| Cold Sleep    | #PLEASE INSERT    | poweroff 1    |

```rb
nsh> alarm 10
..
nsh> poweroff
```
> **_NOTE:_**  Write the command `poweroff` **before** the timer expires!
* The date and time may be set using the command below,
```rb
nsh> date -s "Dec 1 23:34:56 2022"
```
> **_NOTE:_**  This will be stored during Deep/Cold Sleep and when rebooting. However, the RTC timer is cleared when power is cut or the `reset` button pressed.

## 2.3 Watchdog Timer
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/watchdog
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200
```
* The options for the `wdog` command are as follows,

| Option  | Description                                                                                            |
|:-------:|:------------------------------------------------------------------------------------------------------:|
| -d      | Clear WDT by calling ioctl(fd, WDIOC_KEEPALIVE, 0) with ping-delay [msec]                              |
| -p      | Clears WDT for specified time [msec]                                                                   |
| -t      | Sets WDT by calling ioctl(fd, WDIOC_SETTIMEOUT, (unsigned long)wdog.timeout) with ping-delay [msec]    |

```rb
nsh> wdog
```
> **_NOTE:_**  By default, the `wdog` command is set to 2 seconds, and continues to be cleared at a cycle of 500 msec for 5 seconds. The system then reboots without clearing the watchdog timer.

## 2.4 ADC
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/adc_monitor
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200
```
| Option  | Description                                                                                 |
|:-------:|:-------------------------------------------------------------------------------------------:|
| -p      | Specify ADC, (Low-Performance) /dev/lpadc[0-3] or (High-Performance) /dev/hpadc[0-1]        |
| -n      | Specify the number of measurements.                                                         |

<table>
  <tr>
    <th>Pin number</th>
    <td>A0</td>
    <td>A1</td>
    <td>A2</td>
    <td>A3</td>
    <td>A4</td>
    <td>A5</td>
  </tr>
  <tr>
    <th>/dev file</th>
    <td>/dev/lpadc0</td>
    <td>/dev/lpadc1</td>
    <td>/dev/lpadc2</td>
    <td>/dev/lpadc3</td>
    <td>/dev/hpadc0</td>
    <td>/dev/hpadc1</td>
  </tr>
</table>

### 2.4.1 High Performance ADC
* The following would take 10 measurements of High Performance-ADC-0:  
```rb
nsh> adc_monitor -p /dev/hpadc0 -n 10
```
> **_NOTE:_**  The Sampling Frequency is changed in Sensor Control Unit (SCU) clock mode within SDK config menu

The High-Performance ADC clock is calculated by dividing the source clock by fixed values below. The sampling frequency is calculated by dividing the HPADC clock by 2. n is changed within [SDK configuration](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_hpadc_high_performance_adc):  
```rb
System Type -> CXD56xx Package Configuration -> Peripheral Support ->
  ADC -> HPADC0 -> Coefficient of sampling frequency (CONFIG_CXD56_HPADC0_FREQ)
  ADC -> HPADC1 -> Coefficient of sampling frequency (CONFIG_CXD56_HPADC1_FREQ)
```  
![image](https://user-images.githubusercontent.com/44328357/201528933-e05eaa56-faaa-44b0-b600-c8838b6ba67f.png) 

### 2.4.1 Low Power ADC
This ADC operates on low-power rather than high performance and operates **ONLY** on the RTC. [Additional configurations](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_lpadc_low_power_adc) are available with more channels present. 
```rb
System Type -> CXD56xx Package Configuration -> Peripheral Support ->
  ADC -> LPADC0 -> Coefficient of sampling frequency (CONFIG_CXD56_LPADC0_FREQ)
  ADC -> LPADC1 -> Coefficient of sampling frequency (CONFIG_CXD56_LPADC1_FREQ)
  ADC -> LPADC2 -> Coefficient of sampling frequency (CONFIG_CXD56_LPADC2_FREQ)
  ADC -> LPADC3 -> Coefficient of sampling frequency (CONFIG_CXD56_LPADC3_FREQ)
```   
![image](https://user-images.githubusercontent.com/44328357/201529447-75fb71fd-e733-49de-a760-904e7509ce02.png)  

## 2.5 Pulse-Width Modulation
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/pwm
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200
```  
* The following outputs a 2000 Hz PWM signal with a 30% duty cycle to PWM1 for 10 seconds
```rb
nsh> pwm -p /dev/pwm1 -f 2000 -d 30 -t 10
```
> **_NOTE:_**  The PWM frequency depends on the Sensor Control Unit (SCU) clock mode  

| Option  | Description                                        |
|:-------:|:--------------------------------------------------:|
| -p      | Specify 1 of 3 PWM pins using /dev/pwm[0-3]        |
| -f      | Set PWM <frequency> [Hz].                          |
| -d      | Set <duty> ratio from 1-99                         |
| -t      | Output the PWM signal for duration t               |

<table>
  <tr>
    <th>Clock</th>
    <td>SCU32K RTC</td>
    <td>RCOSC</td>
    <td>XOSC</td>
  </tr>
  <tr>
    <th>Frequency</th>
    <td>32.768kHz</td>
    <td>8.2MHz</td>
    <td>13MHz</td>
  </tr>
</table>  

> **_NOTE:_**  Configurations exist for the [PWM clock](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_pwm_frequency_and_duty_ratio) and are dictated by the [GPIO Specification](https://developer.sony.com/develop/spresense/docs/sdk_developer_guide_en.html#_gpiopin_specification).

## 2.6 GPS
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/gnss
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200 -s
```  
* Positioning from GPS would be available using,
```rb
nsh> gnss
```  
> **_NOTE:_**  [GPS longitude/latitude](https://developer.sony.com/develop/spresense/docs/sdk_developer_guide_en.html#_gnss) will be displayed with clear satellite view, else you may receive `No Positioning Data`

## 2.7 Audio
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/audio_recorder
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200 -s
```  
> **_NOTE:_**  The [DSP binary](https://developer.sony.com/develop/spresense/docs/sdk_developer_guide_en.html#_audio_player) needed for encoding needs to be placed in the SD-card `/mnt/sd0/BIN` or SPI-Flash `/mnt/spif/BIN`.

* Load from the SD Card by specifying the DSP Binary path
* The directory of the DSP Binary path may be specified within `audio_recorder_main.cxx` as,
```cpp
#define DSPBIN_PATH "/mnt/sd0/BIN"
#define DSPBIN_PATH "/mnt/spif/BIN"
```  
> **_NOTE:_**  The [SD card](https://forum.developer.sony.com/topic/101/camera-app-cannot-detect-sd-card/4) will be automatically read in the Nutt-Shell environment, and common Linux commands will persist!

* To record audio and the digital signal may be [customised](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_appendix_customize_audio_signal_process_2), 
```rb
nsh> audio_recorder
```  
> **_NOTE:_**  Audio recordings will be saved in `/mnt/sd0/REC`

### 2.7.1 Digital Signal Processing
First enable `[Use Preprocess]` within '[Examples] -> [Audio recorder example]' and update the `nuttx.spk` file using:
```rb
$ make
```  
* The binary file `PREPROC` within `spresense/examples/audio_recorder/worker/src` may then be edited, and will be need to transferred to `/mnt/sd0/BIN` within the SD-card. [#ADD IN](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_system_usbmsc)

## 2.8 Machine Learning
TensorFlow on microcontrollers requires reducing [code-bloat](https://www.tensorflow.org/lite/microcontrollers/build_convert/)
### 2.8.1 Code location
* tf_example NuttShell command: `examples/tf_example`
* Code for using Spresense’s camera and Audio functions: `externals/tensorflow`
* hello_world of TensorFlow LM: `externals/tensorflow/tensorflow-{Git SHA-1}/tensorflow/lite/micro/examples/hello_world`
* micro_speech of TensorFlow LM: `externals/tensorflow/tensorflow-{Git SHA-1}/tensorflow/lite/micro/examples/micro_speech`
* person_detection of TensorFlow LM: `externals/tensorflow/tensorflow-{Git SHA-1}/tensorflow/lite/micro/examples/person_detection`

## 2.9 Camera Tutorial
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ make distclean
$ tools/config.py examples/camera
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200 -s
```  
> **_NOTE:_**  Default `camera` would produce 10 frames, a continuous image would require `camera 0` 

| File/Folder         | Description                                                           |
|:-------------------:|:---------------------------------------------------------------------:|
| camera_main.c       | Implements main() function                                            |
| camera_bkgd.c       | Implements utility functions to control NX (NuttX Graphics System)    |
| camera_fileutil.c   | Implements utility functions that saves data from image sensor        |

### 2.9.1 MultiWebcam Sample Application
IDY Spresense Wi-Fi Addon Board iS110B may send JPEG to a connected Wi-Fi device. There are two modes:
* 1-to-1 communication using Motion JPEG over HTTP transfer protocol
* 1-to-Many communication to retrieve image data (from many devices) using proprietary transfer protocols
  
Sampling based on:
* Spresense camera (V4L2 like I/F)
* multi pthread programming
* socket programming
* Tiny HTTP server

Requires the following hardware:
* Spresense main board
* Spresense camera board
* IDY Wi-Fi Add-on Board iS110B

| File/Folder             | Description                                                           |
|:-----------------------:|:---------------------------------------------------------------------:|
| multiwebcam_main.c      | #INSERT                                            |
| multiwebcam_server.c    | #INSERT    |
| multiwebcam_threads.c   | #INSERT        |
| multiwebcam_util.c      | #INSERT        |
| startup_script/init.rc  | #INSERT        |
| host/                   | #INSERT        |

![image](https://user-images.githubusercontent.com/44328357/202222974-b62e3997-4cbc-4b3d-8474-e33b72eb1540.png)
> **_NOTE:_** Additional information is found in the [developers guide](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_camera_thread)

## 2.10 JPEG Decoder
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/jpeg_decode
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200
```  
> **_NOTE:_** Decodes JPEG files to generate a `YUV4:2:2` format file, with the `.YUV` extension

Requires both the Spresense main board and a JPEG file.
```rb
nsh> jpeg_decode <filename>
```

## 2.11 File Systems
### 2.11.1 SmartFS (Sector Mapped Allocation for Really Tiny Flash)
* The virtual file system [usage](https://cwiki.apache.org/confluence/display/NUTTX/Using+SmartFS) and [structure](https://cwiki.apache.org/confluence/display/NUTTX/SmartFS+Internals) are described.
* The following produces a test file within SPIF,
```rb
nsh> df -h
nsh> echo "This is a test file." > /mnt/spif/test.txt
nsh> ls -l /mnt/spif
nsh> cat /mnt/spif/test.txt
```

* The following will make a root directory,
```rb
nsh> mksmartfs -s 4096 -f /dev/smart0d1 1
```

* Flash may be erased using the `flash_eraseall` command,
```rb
Application Configuration -> System Libraries and NSH Add-Ons
  FLASH Erase-all Command (CONFIG_SYSTEM_FLASH_ERASEALL)
```   

### 2.11.2 FAT file system
* FAT file system is used for the SD card. Functions for [mounting](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_initializing_mount_2) the SD card.

* GPIO interrupt can be set using the `cxd56_gpioint_config` command and utilises the SD Host Controller.
* For issues relating to the [SD card](https://nuttx.yahoogroups.narkive.com/1785ROTY/mount-mount-failed-19-on-lpc1769) and [here](https://forum.developer.sony.com/topic/101/camera-app-cannot-detect-sd-card)

## 2.12 Host Interface
* Usage of `hostif_i2c` and `hostif_spi` examples
* Detailed explanations are available at [1](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_explanation_of_example_code) and [2](https://developer.sony.com/develop/spresense/docs/sdk_developer_guide_en.html#_hostif)

## 2.13 Firmware Update
* Usage of `examples/fwupdate` to develop firmware updates using the `package.sh` script.
* Files that may be updated include `nuttx.spk`, `loader.espk` and `gnssfw.espk` or by creating a single `nuttx.spk` package.
> **_NOTE:_** `package.bin` may be transfered over WiFi or LTE to the SPI-Flash or SD-card storage.

## 2.14 GPIO Utility Tool
* Usage of `feature/gpiotool`
* May be checked using the following command,
```rb
nsh> gpio -h
```

| Command      | Description               |
|:------------:|:-------------------------:|
| gpio stat    | Pin status                |
| gpio conf    | Configure pin settings    |
| gpio read    | Read value                |
| gpio write   | Write value               |


* More information is found [here](https://developer.sony.com/develop/spresense/docs/sdk_developer_guide_en.html#_gpiopin_specification)
* Programming of [GPIO Pins](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_programming)

## 2.15 Power Management IC (PMIC)
## 2.16 USB Mass Storage Class (USB-MSC)
* Usage of `feature/usbmsc` config and the SD card is connected to the Host PC with,
```rb
nsh> msconn
```  

# 3. Programming
* Information related to programming using [SDK](https://developer.sony.com/develop/spresense/developer-tools/api-reference/api-references-spresense-sdk/index.html)
* Required configurations,
```rb
$ tools/config.py feature/gpiotool feature/usbmsc device/sdcard
```  

***

# Security Protocols 
# Communication Protocols

# Spresense Compatibility
## 1. LTE Extension Board
## 2. LTE Implementation
### 2.1 LTE_HTTP_GET
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/lte_http_get
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200
```  
> **_NOTE:_**  LTE version `RK_03_00_00_00_00_04121_001` means that the TLS communication API may [not work](https://developer.sony.com/develop/spresense/downloads/lte_downloads/lte_updatenote_rk_03)

The following would require:
* Spresense Main Board
* Spresense LTE Extension Board
* [SIM card](https://developer.sony.com/develop/spresense/specifications/spresense-lte-sim-list/)
* microSD card

Set Access Point Name (APN) parameter depending on the SIM used  
```rb
Application Configuration -> Spresense SDK -> Examples -> HTTP Get method using LTE example
- Access Point Name (CONFIG_EXAMPLES_LTE_HTTP_GET_APN_NAME)
- IP type Selection (IPv4 / IPv6 / IPv4/v6)
- Authentication type Selection
- Username used for authentication (CONFIG_EXAMPLES_LTE_HTTP_GET_APN_USERNAME)
- Password used for authentication (CONFIG_EXAMPLES_LTE_HTTP_GET_APN_PASSWD)
```   

```rb
nsh> lte_http_get <url>
```
> **_NOTE:_**  UTL must start with `http://` or `https://` else `http://example.com/index.html` will be utilised. Possible implications for outdated [LTE firmware](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_lte_tutorials)

* HTTP post-method using `wget_post` for data posting. Outputing the downloaded file to the serial terminal and not to `+`. This can be saved to a file by modifying the `app_wget_cb()` function
```cpp
wget_post(url, "Hello Spresense world!!", g_app_iobuffer, APP_IOBUFFER_LEN, app_wget_cb, NULL);
``` 

```cpp
static void app_wget_cb(FAR char **buffer, int offset, int datend, FAR int *buflen, FAR void *arg)
{
  int fd;
  fd = open("/mnt/spif/index.html", (O_WRONLY | O_APPEND));
  if ((fd < 0) && (errno == ENOENT))
  {
    fd = open("/mnt/spif/index.html", (O_CREAT | O_WRONLY), 0666);
  }
  /* Write HTTP data to local file */
  
  (void)write(fd, &((*buffer)[offset]), datend - offset);

  close(fd);
}
``` 

> **_NOTE:_**  The file `/mnt/spif/index.html` will be save in append mode, and will need to be removed using `rm /mnt/spif/index.html` before running `lte_http_get`. Contents viewed using `cat command`

### 2.2 LTE_TLS
Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/lte_tls
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200
```  

> **_NOTE:_**  Alongside the above configuration SDK `tools/config.py -m`, additional configs must be changed:
```rb
Application Configuration -> Spresense SDK -> Examples -> TLS data communication over LTE Network Example
  -> Directory for server certification files (CONFIG_EXAMPLES_LTE_TLS_CERTS_PATH)
```   

```rb
nsh> lte_tls <url>
```
> **_NOTE:_**  Method uses POST method of HTTP for sending data. Successful data transmission will output `HTTP status code = 200`

* Function `create_http_post()` creates the data for POST HTTP
```cpp
static int create_http_post(const char *host, const char *path, char *buffer, size_t buffer_size)
{
  const char *post_data = "Spresense!";
  const char http_post_request[] = "POST %s HTTP/1.1\r\n" "HOST: %s\r\n"
                                   "Connection: close\r\n" "Contact-Length: %d\r\n" "\r\n" "%s";
  return snprintf(buffer, buffer_size, http_post_request, path, host, strlen(post_data), post_data);
}
``` 

### 2.3 Downloading the root CERT for HTTPS server access
TLS communication for HPPTS server access requires downloading and copying the root certificate. Spresense uses [MbedTLS](https://www.trustedfirmware.org/projects/mbed-tls/) for secure TLS communication, using either:

| Certificate                      | Description                                                           |
|:--------------------------------:|:---------------------------------------------------------------------:|
| DER Encoded Binary X.509 (DER)   | Binary file in DER format use the `.cer` extension                    |
| Base 64 Encoded X.509 (PEM)      | ASCII Text files in Base 64 format use the `.pem` / `.cer` extension  |

Further instructions are available on the [developers guide](https://developer.sony.com/develop/spresense/docs/sdk_tutorials_en.html#_how_to_download_a_root_certificate_for_https_server_access)

### 2.4 LTE MQTT (MQ Telemetry Transport) - M2M
Connection to MQTT Broker using LTE communication, and publishes/subscribes a topic name. Build the defconfig shown below and flash to the Spresense:
```rb
$ cd spresense/sdk
$ tools/config.py examples/lte_mqtt
$ make
$ tools/flash.sh -c /dev/ttyUSB0 -b 500000 nuttx.spk
$ minicom -D /dev/ttyUSB0 -b 115200
```  
> **_NOTE:_**  Follow the predefined instructions above for configuring `tools/config.py -m` in-which `topicname` is the subscribed name

```rb
nsh> lte_mqtt topicname <options>
```

| Options               | Description                                               |
|:---------------------:|:---------------------------------------------------------:|
| --host                | MQTT Broker hostname, default `localhost`                 |
| --port                | Connected Port, default `1883`                            |
| --qos                 | Quality of Service value between 0 and 2, default `2`     |
| --delimiter           | Delimiter with default `\n`                               |
| --clientid            | Client ID with default as `stdout_subscriber`             |
| --username            | Username with default as unset                            |
| --password            | Password with default as unset                            |
| --showtopics          | Whether to show topic-names (on / off), default 'off'     |
| --cafile <file>       | Path for trusted CA certification                         |
| --cert <file>         | Path for client certification                             |
| --key <file>          | Path for client private key                               |
| --publish <message>   | <message> to publish, `subscribe` if not specified        |

> **_NOTE:_**  Spresense does not support `localhost` for `--host`

* Connecting to an MQTT Broker and subscribe to a topic-name, displaying the message on the serial port.
* A different operation is used to publish the message (`mosquitto-clients` etc.)
```rb
nsh> lte_mqtt /test --host test.mosquitto.org 
```

***


