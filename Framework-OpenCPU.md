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
First Update Firmware and **Make Backup of NVDM Fields**

IoT Tool, [Backup] button, check-box "Backup", select file for backup (**use IMEI as name**), [Start] and keep the file

**If you upload application to module you lose standart AT command via uarts**

## How to restore AT command interface:

## INI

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

## Example
```C
/*  WizIO 2018 Georgi Angelov
    http://www.wizio.eu/
#   https://github.com/Wiz-IO
*/

#include "custom_feature_def.h"
#include "ql_type.h"
#include "ql_stdlib.h"
#include "ql_trace.h"
#include "ql_uart.h"
#include "ql_error.h"

#ifdef CORE_BC66
#   define DPORT UART_PORT0 
#else
#   define DPORT UART_PORT1
#endif

static Enum_SerialPort m_myUartPort = DPORT; 
#define DEBUG_ENABLE 1
#if DEBUG_ENABLE > 0
#define DEBUG_PORT  DPORT
#define DBG_BUF_LEN   512
static char DBG_BUFFER[DBG_BUF_LEN];
#define APP_DEBUG(FORMAT,...) {\
    Ql_memset(DBG_BUFFER, 0, DBG_BUF_LEN);\
    Ql_sprintf(DBG_BUFFER,FORMAT,##__VA_ARGS__); \
    if (UART_PORT2 == (DEBUG_PORT)) {\
        Ql_Debug_Trace(DBG_BUFFER);\
    } else {\
        Ql_UART_Write((Enum_SerialPort)(DEBUG_PORT), (u8*)(DBG_BUFFER), Ql_strlen((const char *)(DBG_BUFFER)));\
    }\
}
#else
#define APP_DEBUG(FORMAT,...) 
#endif

static void CallBack_UART_Hdlr(Enum_SerialPort port, Enum_UARTEventType msg, bool level, void* customizedPara){}

void proc_main_task(void) {
    s32 ret;
    ST_MSG msg;
    Ql_UART_Register(m_myUartPort, CallBack_UART_Hdlr, NULL);
    Ql_UART_Open(m_myUartPort, 115200, FC_NONE);
    APP_DEBUG("PlatformIO - Quectel OpenCPU 2019 Georgi Angelov\n");  
    while (1) {
         Ql_OS_GetMessage(&msg);
        switch(msg.message) {
            case MSG_ID_RIL_READY:                
                Ql_RIL_Initialize();
                APP_DEBUG("RIL is ready\n");
                break;  
            case MSG_ID_URC_INDICATION: 
                APP_DEBUG("MSG_ID_URC_INDICATION: %d, %d\n", msg.param1, msg.param2);  
                if (msg.param1 == 5 && msg.param2 == 1) { 
                    APP_DEBUG("Network Connected\n");  
                }                           
            default: 
                break;
        }       
    } 
}
```
