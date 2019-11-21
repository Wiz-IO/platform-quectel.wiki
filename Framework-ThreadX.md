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

;board_build.base = 
;   empty is 0x40000000 or 0x43000000

;board_build.sdk =  
;   empty is SDK2 or SDK2831 SDK325 SDK424

;board_build.heap = 
;   empty is -D HEAP=1048576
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
_note: in process, there may be bugs_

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
;board_build.base = ; empty is 0x40000000 or 0x43000000
;board_build.sdk =  ; empty is SDK2 or SDK2831 SDK325 SDK424 
;board_build.heap = ; empty is -D HEAP=1048576
```

## Arduino Examples
* ( will more ) [LINK](https://github.com/Wiz-IO/platformio-quectel-examples/tree/master/Arduino/bg96)
