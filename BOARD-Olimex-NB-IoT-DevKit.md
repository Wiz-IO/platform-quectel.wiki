# Before Start

![OLIMEX](https://raw.githubusercontent.com/Wiz-IO/LIB/master/images/olimex-bc66.jpg)

**Check firmware and update if need**
```
ATI
ATIQuectel_Ltd
Quectel_BC66
Revision: BC66NBR01A04
OK
```

**Config and Store APN**
```
AT+CFUN=1

//Enable scrambling function (required once)
AT+QSPCHSC=1

//Set default APN for PDP context (required once)
AT*MCGDEFCONT="IP","apn_from_operator"

//Reboot the module
AT+QRST=1
```

**Test Connect**
```
//Select band
AT+QBAND=1,8

AT+CEREG=5
AT+CEREG=5OK
AT+CEREG?+CEREG: 5,2

OK
+CEREG: 1,"00C7","0092A5CA",9,0,0,"00100011","01000100"
+IP: 10.177.40.142
```

#Arduino
```ini
[env:bc66]
platform = quectel
board = Olimex-NB-IoT-DevKit
framework = arduino
;board_build.firmware = BC66R01A07 ; default board firmware is 4
upload_port = COM18
monitor_port = COM18
monitor_speed = 115200
```

