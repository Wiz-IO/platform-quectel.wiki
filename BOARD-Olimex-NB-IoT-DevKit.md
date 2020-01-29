**Store** [Comet Electronics](https://store.comet.bg/en/Catalogue/Product/51891/)

**Store** [Olimex NB IoT DevKit](https://www.olimex.com/Products/IoT/NB-IoT/NB-IoT-DevKit/open-source-hardware)

[Hardware documents](https://github.com/OLIMEX/NB-IoT/tree/master/HARDWARE)

![pin-outs](https://raw.githubusercontent.com/OLIMEX/NB-IoT/master/HARDWARE/NB-IoT-DevKit-pinout.png)

# Before Start

![OLIMEX](https://raw.githubusercontent.com/Wiz-IO/LIB/master/images/olimex-bc66.jpg)

## Check firmware and update if need
```
ATI
ATIQuectel_Ltd
Quectel_BC66
Revision: BC66NBR01A04
OK
```

## Config and Store APN
```
AT+CFUN=1

//Enable scrambling function (required once)
AT+QSPCHSC=1

//Set default APN for PDP context (required once)
//This make auto connect to provider
AT*MCGDEFCONT="IP","apn_from_operator" <---------- edit this

//Reboot the module
AT+QRST=1
```
_if you forget this, send commands with an application_
* Ql_RIL_SendATCmd( AT+QSPCHSC=1 .... )
* Ql_RIL_SendATCmd( AT*MCGDEFCONT="IP" .... )


**Test Connect**
```
//Select your band:
AT+QBAND=1,8 <----
//8:  900 MHz
//2: 1900 MHz
//...

AT+CEREG=5
AT+CEREG=5OK
AT+CEREG?+CEREG: 5,2

OK
+CEREG: 1,"00C7","0092A5CA",9,0,0,"00100011","01000100"
+IP: 10.177.40.142
```
# Linux drivers, tools... 

In order to use Olimex NB-IoT-Devkit with Linux based OS you must have the following driver installed

https://github.com/OLIMEX/ch340-dkms

To restore AT firmware on Olimex NB-IoT Devkit, please follow the instructions in the link bellow

https://github.com/OLIMEX/NB-IoT/tree/master/SOFTWARE/AT_restore_tool

**Other Drivers**
* [Linux](https://github.com/OLIMEX/ch340-dkms)
* [Mac](https://www.olimex.com/Products/Breadboarding/BB-CH340T/resources/CH341SER_MAC.ZIP)
* [Android](https://www.olimex.com/Products/Breadboarding/BB-CH340T/resources/CH341SER_ANDROID.ZIP)
* [Windows](https://www.olimex.com/Products/Breadboarding/BB-CH340T/resources/CH341SER.zip)

# ATTENTION

**Before start OpenCPU or Arduino, make NVDM backup**
* Use **IoT Flash Tool**
* [Backup] button, check-box "Backup", select file for backup (use IMEI as name)
* [Start] and keep the file

# Arduino
Curently support firmwares 
* BC66NBR01A04V01
* BC66NBR01A05V01
* **BC66NBR01A07 (recommended)**

```ini
[env:bc66]
platform = quectel
board = Olimex-NB-IoT-DevKit
framework = arduino
;board_build.firmware = BC66R01A07 ; default board firmware is A04
upload_port = COM18
monitor_port = COM18
monitor_speed = 115200
```

[TEST EXAMPLE](https://github.com/Wiz-IO/platformio-quectel-examples/blob/master/Arduino/bc66/get_info/src/main.cpp)

```
Olimex-NB-IoT-DevKit
Arduino      BC66NBR01A04
IMEI         867997030329873
UID          617711B0945FBC114EDCF9A30F35ECE5
MCCMNC       28401
IMSI         9284011911698783
ICCID        89359011870169878300
Rx level     -75 dbm
Rx quality   0
Rx access    6
Cell cid     9610698
Cell tac     199
Cell mlts    "19/10/15,08:31:16+03", "DST +1 in use","A1 BG",0,"A1 BG",0,"+03"
Elapsed: 2720 mili seconds
```

**Other examples:** [Arduino](https://github.com/Wiz-IO/platformio-quectel-examples/tree/master/Arduino/bc66)  [OpenCPU](https://github.com/Wiz-IO/platformio-quectel-examples/tree/master/OpenCPU/bc66)