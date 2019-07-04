## Quectel Framework for [PlatformIO](http://platformio.org)
* ThreadX is default API for user applications inside the modules with Qualcomm chipset
* [Module BG96](https://www.quectel.com/product/bg96.htm) (GPRS + CAT/NB + GPS)
* [Quectel Support](https://www.quectel.com/support/contact.htm)

## Firmwares and ThreadX SDK
* **SDK2 used by default** ( 2.7.3.3 )
* * BG96MAR02A07M1G_BETA0310A
* * BG96MAR02A09M1G_01.011.01.011 ( **recommended** )
* SDK2831 (see SDK2 )
* SDK325 ( not tested, later ) MMU Enabled [Memory Management Unit]
* SDK424 ( not tested, later ) MMU Enabled [Memory Management Unit]



## BG96 
**Curently support SDK2 (can work with SDK3xx and SDK4xx)**

```ini
[env:bg6]
platform = quectel
framework = threadx
board = bg96
;board_build.sdk = ; empty = SDK2 
;upload_port = COM12 ; not ready
...
```

