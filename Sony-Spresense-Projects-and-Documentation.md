# Projects using Sony Spresense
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
* Finally, Clone the Spresense SDK with submodule. The `recursive` option ensures all subdirectories are copied.
```rb
$ git clone --recursive https://github.com/sonydevworld/spresense.git
```
### 1.3 Pre-requisites
Before coding with the Spresense, run the code below to activate all installed tools.
```rb
$ source ~/spresenseenv/setup
```
Next, connect the Spresense to your device via USB and allow for the `<user>` to join the `dialout` group which permits full and direct access to serial ports.
```rb
$ sudo usermod -a -G dialout <user-name>
```

