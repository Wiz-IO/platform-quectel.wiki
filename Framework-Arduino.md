**Quectel Arduino Framework for [PlatformIO](http://platformio.org)**

* [Quectel Home](https://www.quectel.com/) 
* [Quectel Support](https://www.quectel.com/support/contact.htm)
* [Module M66](https://www.quectel.com/product/m66.htm) (GPRS)
* [Module MC60](https://www.quectel.com/product/mc60.htm) (GPRS + GPS)
* [Module BC66](https://www.quectel.com/product/bc66.htm) (LPWA IoT LTE CAT/NB)

## BC66, BC26 Standart ( OpenCPU ) version

```ini
[env:bc66]
platform = quectel
framework = arduino
board = bc66
;build_flags = -D DEBUG=1
...
```

## BC66 Extended version

The extended API is dependent on firmware version. The API support direct calls to the core as freeRTOS, lvip, mbedtls, http, mqtt etc. API has soft protection of not correct versions... 

**Curently support BC66NBR01A04V01**  _( BC66NBR01A05V01 in development )_

```ini
[env:bc66-te-b]
platform = quectel
framework = arduino
board = bc66-te-b
board_build.fw = BC66NBR01A04V01 ; firmware version
build_flags = -D DEBUG=1
...
```

**M66, MC60, BG96, EC2x Comming soon...**