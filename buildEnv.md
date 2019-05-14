# Building

That project is using arduino-cmake-stm32, you need to setup the arduino ide, then never use it again :)
## Installation : 
* Install arduino ( a recent version, the one from debian is WAY too old)
* Install stm32duino : 

`mkdir -p  $HOME/Arduino `

`mkdir -p  $HOME/Arduino/hardware`

`cd $HOME/Arduino/hardware`

`git clone  https://github.com/rogerclarkmelbourne/Arduino_STM32.git arduino`

## Configure Arduino ide for stm32:
Start the ide, in board manager  install "Arduino SAM board (cortex m3), that will install the toolchain
It should end up in 
_$HOME/.arduino15/packages/arduino/tools/arm-none-eabi-gcc/4.8.3-2014q1/bin/_
## Compilation
Checkout the project

`git submodule update --init`

edit CMakeLists to point to your path (PLATFORM_PATH & TOOLCHAIN_PATH)

i.e. the default value is 
SET(PLATFORM_PATH "/home/fx/Arduino/hardware/arduino/")
SET(PLATFORM_TOOLCHAIN_PATH "/home/fx/.arduino15/packages/arduino/tools/arm-none-eabi-gcc/4.8.3-2014q1/bin/")

Replace "fx" by your user name

`mkdir build`

`cd build`

`cmake ..`

`make`

you should have a dsoxxxx.elf

_