* Open PlatformIO Home Page
* [+ New Project]

Project Wizard
* enter Name
* enter Board: m66 [or mc60, bc66 ... module name]
* enter Framework: opencpu, arduino - whatever
* [Finish] 

From created project open: **platformio.ini** and edit 'framework':
```ini
[env:bc66]
platform = quectel
framework = opencpu ; arduino threadx openlinux
board = bc66  
;build_flags = -D DEBUG=1
;upload_port = COM8 ;manual selection
;monitor_port = COM8
;monitor_speed = 115200
```
**Project src folder:** Add files ... whatever.c or whatever.cpp

**PlatformIO Tasks**

Rebuilt IntelliSense Index (once)

Build, Upoald, Enjoy...
