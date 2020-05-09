# Building

That project is using arduino-cmake-stm32, you need to setup the arduino ide, then never use it again :)
## Installation : 
* Install arduino ( a recent version, the one from debian is WAY too old)

## Configure Arduino ide for stm32:
Start the ide, in board manager  install "Arduino SAM board (cortex m3), that will install the toolchain
It should end up in 
_$HOME/.arduino15/packages/arduino/tools/arm-none-eabi-gcc/4.8.3-2014q1/bin/_

Better, i'd strongly suggest to use the toolchain from https://github.com/stm32duino/arm-none-eabi-gcc.git: it generates much smaller code

## Compilation
Checkout the project and fetch the submodules if you didnt use --recurse-submodules

`git submodule update --init`

edit platformConfig to point to your toolchain / Arduino installation

SET(PLATFORM_TOOLCHAIN_PATH "/home/fx/.arduino15/packages/arduino/tools/arm-none-eabi-gcc/4.8.3-2014q1/bin/")

SET(ARDUINO_SDK_PATH "/c/dev/Arduino")

`mkdir build`

`cd build`

`cmake [OPTIONS] ..`

with OPTIONS

* -DDUSE_VANILLA_HW=True  if you have the vanilla hardware, else the USB version will be built. Default=USB
* -DDUSE_GD32F303=False, else the STM32F103 version will be built. The STM32F103 is the one you have when you buy a DSO Shell. Default=GD32F303!

`make`

Uou should have a Dso150_GD32F303_usb.elf,Dso150_GD32F303_vanilla.elf ,Dso150_STM32F103_usb.elf or Dso150_STM32F103_vanilla.elf depending which flavor you chose.

_