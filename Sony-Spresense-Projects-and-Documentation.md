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
* You will first need some packages using Debians' Advanced Packaging Tool (apt) command:
```rb
$ sudo apt install screen git wget
```

| Package  | Description                           |
|:--------:|:-------------------------------------:|
| screen   | Display Nutt-Shell command-line       |
| git      | Cloning from Spresense git repository |
| wget     | Downloading additional files          |



