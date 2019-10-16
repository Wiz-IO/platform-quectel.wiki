**Quectel Arduino Framework for [PlatformIO](http://platformio.org)**

* The framework make standart GNU application for Linux 2.6.x (float-soft)
* [Module EC21](https://www.quectel.com/product/ec21.htm) (LTE + GPS)
* [Module EC25](https://www.quectel.com/product/ec25.htm) (LTE + GPS)
* [Quectel Support](https://www.quectel.com/support/contact.htm)

## Install
OpenLinux is very big for auto-install, so...
* Install [gcc-linaro-7.2.1-2017.11-i686-mingw32_arm-linux-gnueabi](https://releases.linaro.org/components/toolchain/binaries/7.2-2017.11/arm-linux-gnueabi/)
* Open file C:\Users\USER_NAME\.platformio\packages\toolchain-gcc-ec25\package.json
* Edit path to compiler folder "path":"D:\\ARM\\gcc-linaro.....arm-linux-gnueabi"


## INI
```ini
[env:ec2x]
platform = quectel
framework = openlinux
board = ec2x
;mdm = path_to_mdm9607_folder
...
```
