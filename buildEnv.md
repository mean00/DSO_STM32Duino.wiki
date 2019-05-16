# Building

That project is using arduino-cmake-stm32, you need to setup the arduino ide, then never use it again :)
## Installation : 
* Install arduino ( a recent version, the one from debian is WAY too old)
* Install stm32duino : 

`mkdir -p  $HOME/Arduino `

`mkdir -p  $HOME/Arduino/hardware`

`cd $HOME/Arduino/hardware`

`git clone  https://github.com/rogerclarkmelbourne/Arduino_STM32.git arduino`

/!\ Important : The path where stm32duino is MUST end up by arduino. It's a limitation of arduino-cmake-stm32
You can put it wherever you want, as long as it ends up by arduino

## Configure Arduino ide for stm32:
Start the ide, in board manager  install "Arduino SAM board (cortex m3), that will install the toolchain
It should end up in 
_$HOME/.arduino15/packages/arduino/tools/arm-none-eabi-gcc/4.8.3-2014q1/bin/_
## Compilation
Checkout the project and fetch the submodules if you didnt use --recurse-submodules

`git submodule update --init`

edit CMakeLists to point to your path (PLATFORM_PATH & TOOLCHAIN_PATH) or specify them through cmake (see later)

i.e. the default values are

SET(PLATFORM_PATH "/home/fx/Arduino/hardware/arduino/")

SET(PLATFORM_TOOLCHAIN_PATH "/home/fx/.arduino15/packages/arduino/tools/arm-none-eabi-gcc/4.8.3-2014q1/bin/")

`mkdir build`

`cd build`

`cmake [OPTIONS] ..`

with OPTIONS

* -DDUSE_VANILLA_HW=True  if you have the vanilla hardware, else the USB version will be built
* -DPLATFORM_PATH=xxxx -DPLATFORM_TOOLCHAIN_PATH=yyyy  if you want to specify the paths without changing the cmakelists

`make`

you should have a dso150_usb.elf or dso150_vanilla.elf depending which flavor you chose

_