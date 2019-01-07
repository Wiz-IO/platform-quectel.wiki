**Quectel Arduino Framework for [PlatformIO](http://platformio.org)**

* [Module M66](https://www.quectel.com/product/m66.htm) (GPRS)
* [Module MC60](https://www.quectel.com/product/mc60.htm) (GPRS + GPS)
* [Module BC66](https://www.quectel.com/product/bc66.htm) (LPWA IoT LTE CAT/NB)
* [Quectel Support](https://www.quectel.com/support/contact.htm)

**BC66, BC26 ATTENTION:**
* **If you upload application to module you lose standart AT command via uarts**
* Update Firmware and **Make Backup of NVDM Fields**

IoT Tool, [Backup] button, check-box "Backup", select file for backup (**use IMEI as name**), [Start] and keep the file

## INI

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

## Example
```C
#include "Arduino.h"

void setup(){
    pinMode(LED_BUILTIN, OUTPUT);
    Serial.begin(115200);
    Serial.println("[SETUP] Quectel");    
}

void loop(){
    static int led = 0;
    digitalWrite(LED_BUILTIN, ++led ^ 1);
    Serial.println("[LOOP]");
    delay(5000);
}
```