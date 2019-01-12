* [Install VSCode](https://code.visualstudio.com/download)
* [Install PlatformIO](https://platformio.org/platformio-ide)
* Run VSCode
* [Install platform-quectel](https://github.com/Wiz-IO/platform-quectel/wiki/PLATFORM-QUECTEL#quectel-development-platform-for-platformio)
* PlatformIO Home Page [+ New Project]

Project Wizard
* enter Name
* enter Board: m66 _[or mc60, bc66 ... quectel module name]_
* enter Framework: opencpu, arduino - whatever
* [Finish] 

From created project open **platformio.ini** and edit keyword values:
```ini
[env:bc66] ; don`t touch
platform = quectel ; don`t touch
framework = opencpu ; arduino threadx openlinux
board = bc66 ; or
;build_flags = -D DEBUG=1
;upload_port = COM8 ; comm port manual selection
;monitor_port = COM8
;monitor_speed = 115200
```
**Project src folder:** Add files ... whatever.c or whatever.cpp(for Arduino)

**PlatformIO Tasks**

Rebuilt IntelliSense Index (once)

Build, Upoald, Enjoy...
