**Quectel Arduino Framework for [PlatformIO](http://platformio.org)**

* [Module EC21](https://www.quectel.com/product/ec21.htm) (LTE + GPS)
* [Module EC25](https://www.quectel.com/product/ec25.htm) (LTE + GPS)
* [Quectel Support](https://www.quectel.com/support/contact.htm)

## EC2x - NOT READY
**in development**

## Install
OpenLinux "platform" is very big for auto-install, so:
* Install [gcc-linaro-7.2.1-2017.11-i686-mingw32_arm-linux-gnueabi](https://releases.linaro.org/components/toolchain/binaries/7.2-2017.11/arm-linux-gnueabi/)
* Put path_to_gcc/bin to PATH

```ini
[env:ec2x]
platform = quectel
framework = openlinux
board = ec2x
;build_flags = -D DEBUG=1
...
```
