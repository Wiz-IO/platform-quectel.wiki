**Quectel OpenCPU Framework for [PlatformIO](http://platformio.org)**

OpenCPU is an embedded development solution for M2M field that GSM/GPRS module can be designed
as the main processor. And it has been designed to facilitate the design and accelerate the application
development. OpenCPU makes it possible to create innovative applications and embed them directly into
Quectel GSM/GPRS modules to run without external MCU. It has been widely used in M2M field, such as
tracker & tracing, automotive, energy...

* [Quectel Home](https://www.quectel.com/) 
* [Quectel Support](https://www.quectel.com/support/contact.htm)
* [Module M66](https://www.quectel.com/product/m66.htm) (GPRS)
* [Module MC60](https://www.quectel.com/product/mc60.htm) (GPRS + GPS)
* [Module BC66](https://www.quectel.com/product/bc66.htm) (LPWA IoT LTE CAT/NB)

**BC66, BC26 ATTENTION:**
* Update firmware version
* Make Backup of NVDM Fields (module "eeprom")
* IoT Tool, [Backup] button, check-box "Backup", select file for backup (**use IMEI as name**), [Start] and keep the file
* Now you can start all and you can restore the module if need
* Note: if you upload application to module you lose standart AT command via uarts (with backup file you can restore this)

## Stable versions

```ini
[env:bc66]
platform = quectel
framework = opencpu
board = bc66
;build_flags = -D DEBUG=1
...
```

```ini
[env:m66]
platform = quectel
framework = opencpu
board = m66
;build_flags = -D DEBUG=1
...
```

```ini
[env:mc60]
platform = quectel
framework = opencpu
board = mc60
;build_flags = -D DEBUG=1
...
```


