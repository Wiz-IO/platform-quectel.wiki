## Quectel BG96 Framework for [PlatformIO](http://platformio.org)
* ThreadX is default API for user applications inside the modules with Qualcomm chipset
* [Module BG96](https://www.quectel.com/product/bg96.htm) (GPRS + CAT/NB + GPS)
* [Quectel Support](https://www.quectel.com/support/contact.htm)

## Firmwares and Quectel BG96 ThreadX SDK
* **SDK2 used by default ( recommended  )** (2.7.3.3) firmwares labeled with BG96...R02...
* * BG96MAR02...ALL
* * **BG96MAR02A09M1G_01.011.01.011 ( recommended )**
* SDK2831 ( see SDK2 )
* _SDK325_ ( in progress ) MMU Enabled 
* * BG96MAR03A03M1G_01.002.01.002 ( in progress )
* _SDK424_ ( not tested ) MMU Enabled 

## Documentations, Firmwares and Tools ask Quectel
* Integrated application uploader ( Windows & Unix-like )
* QFlash ( Windows )
* QEFS Explore ( Windows )

## Create New Project
* PlatformIO Home - New Project
* * Name: { project-name }
* * Board: bg96 _( search bg96 )_
* * Framework: **ThreadX**
* * Тhe platform will create as template **main.c**

## Project INI file
```ini
[env:bg6]
platform = quectel
framework = threadx
board = bg96

; select DM COM Port
upload_port   = COM12 

; select module uart
monitor_port  = COM34 
monitor_speed = 115200

;board_build.base = ; empty is 0x40000000
;board_build.sdk =  ; empty is SDK2, other SDK2831 SDK325 SDK424
;board_build.heap = ; empty is -D HEAP=1048576
```

## The MAIN entry
```c
#include <txm_module.h>
__attribute__((section(".library"))) int TXM_MODULE_THREAD_ENTRY(void) {
    while (1) {
        tx_thread_sleep(1000); // USE ONLY HERE
    }
}
```
_remark: attribute section library is used only for 'sorting' ... can be removed_
## Thread Examples
* From SDK 3 [LINK](https://github.com/Wiz-IO/platformio-quectel-examples/tree/master/ThreadX/bg96)

## NOTES

Sometimes user application crash on developing ( MMU, NULL, allocate ... etc ) 

and application can not be removed or upload new ...

**Solution 1**

Use SIM card as "key" 

begin project with **wait SIM ready** ... **qapi_Device_Info_Get(QAPI_DEVICE_INFO_SIM_STATE_E ... )**

and next allocate resources. If app crash, remove sim, reset module and upload new app ...

**Solution 2**

* Reflash ( _slow_ )
* Reflash only EFS ( **fast** )
* * Download [this python scrypt](https://github.com/Wiz-IO/platformio-quectel-examples/blob/master/ThreadX/bg96/BG96_CLEAN_EFS.py)
* * and read the scrypt beginning for instructions

# ARDUINO Applications 
**Note: is in process, there may be bugs**

![Arduino Quectel BG96](https://raw.githubusercontent.com/Wiz-IO/LIB/master/images/quectel-bg96-arduino.jpg) 

Video https://www.youtube.com/watch?v=OjdAD0WR6vw

Tested with SDK2 
* * BG96MAR02A07M1G_BETA0310A
* * **BG96MAR02A09M1G_01.011.01.011 ( recommended )**
* other - later

## Create New Project
* PlatformIO Home - New Project
* * Name: { project-name }
* * Board: bg96 _( search bg96 )_
* * Framework: **Arduino**

## Project INI file
```ini
[env:bg6]
platform = quectel
framework = arduino
board = bg96
upload_port   = COM34 ; select DM COM Port
monitor_port  = COM24 ; select module uart
monitor_speed = 115200
;board_build.base = ; empty is 0x40000000
;board_build.sdk =  ; empty is SDK2 
;board_build.heap = ; empty is -D HEAP=1048576
```

## Arduino Examples
* ( will more ) [LINK](https://github.com/Wiz-IO/platformio-quectel-examples/tree/master/Arduino/bg96)

## ThreadX UNIX-LIKE ( stdio library in process )

```c
void http_get(const char *str_ip, const char *s_request)
{
    int sock = socket(AF_INET, SOCK_STREAM, 0);
    printf("[SOC] Socket = %d\n", sock);
    struct sockaddr_in address;
    address.sin_addr.s_addr = inet_addr(str_ip);
    address.sin_family = AF_INET;
    address.sin_port = htons(80);
    int rc = connect(sock, (struct sockaddr *)&address, sizeof(address));
    printf("[SOC] Connect = %d\n", rc);
    rc = write(sock, s_request, strlen(s_request));
    printf("[SOC] Write = %d\n", rc);
    rc = read(sock, http_buffer, sizeof(http_buffer));
    printf("[SOC] Read = %d\n", rc);
    printf("%.*s", sizeof(http_buffer), http_buffer);
    rc = close(sock);
    printf("[SOC] Close = %d\n", rc);
}

void TEST_SOCKET(void)
{
    printf("\n -= TEST SOCKET =-\n");
    int dss = open("/dss/act", 0); // open Data-Call, default GPRS, IPv4, connect blocked
    http_get(HOST_IP, HTTP_REQUEST);
    close(dss);
    printf("\n");
}
```
