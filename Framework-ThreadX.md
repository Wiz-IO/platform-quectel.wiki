**Quectel Framework for [PlatformIO](http://platformio.org)**
* PORT IS NOT READY... soon
* ThreadX is default API for user applications inside the modules with Qualcomm chipset
* [Module BG96](https://www.quectel.com/product/bg96.htm) (GPRS + CAT/NB + GPS)
* [Quectel Support](https://www.quectel.com/support/contact.htm)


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

