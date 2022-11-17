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