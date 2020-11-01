## OpenLinux and Arduino ( EC2x )

* The framework make standart Linux/POSIX application for Linux 2.6.x ( float-soft ) 
* The application is executed inside module ( approximately as Raspberry PI Zero ... but with LTE and GPS)
* [Module EC21](https://www.quectel.com/product/ec21.htm) (LTE + GPS)
* [Module EC25](https://www.quectel.com/product/ec25.htm) (LTE + GPS)
* [Quectel Support](https://www.quectel.com/support/contact.htm)
* Ask your local Quectel support for all documentation...

## Install Notes
**OpenLinux is very big for auto-install, so...**
* Install [gcc-linaro_VERSION_arm-linux-gnueabi](https://releases.linaro.org/components/toolchain/binaries/7.2-2017.11/arm-linux-gnueabi/)  **SOFT FLOAT** or other arm-linux-gnueabi-sf
* Open file C:\Users\USER_NAME\.platformio\packages\toolchain-gcc-ec25\package.json
* Edit path to compiler folder "path": **"D:\\ARM\\gcc-linaro.....arm-linux-gnueabi"**

![path](https://raw.githubusercontent.com/Wiz-IO/LIB/master/images/open-linux-path.png)

## EC2x Firmwares
* All with OpenLinux SDK

## MANUAL Upload & Run via ADB
* //// _Upload_
* * **adb push app_name /home/root** 
* //// _Change the access permissions and run aplication_
* * **adb shell**
* * **cd /home/root**
* * **chmod +x app_name** 
* * **./app_name** 
* //// _printf() result is in adb shell_

## INI default
```ini
[env:ec2x]
platform = quectel
framework = openlinux
board = ec2x
```
## Basic example
```c
#include <stdio.h>
#include <unistd.h>

int main(void)
{
    while (1)
    {
        printf("LOOP "); // result is in ADB shell
        sleep(4);
    }
    return 0;
}
```
