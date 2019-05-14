# Flashing
There are 2 files to flash :+1:
* The bootloader : Any bluepill bootloader will do, i've uploaded one in the download section (pb7_nowait.elf)
You only need to do it once
* The firmware itself

If you did the usb mod, you can probably do a firmware upgrade through usb later on.

## Flashing with blackmagic

Power on the DSO and immediately try to flash the bootloader, you might have to try several times

`arm-none-eabi-gdb -ex "target extended-remote /dev/XXXXX" -ex "monitor swdp_scan" -ex "attach 1" -ex "mon option erase" -ex "load pb7_nowait.elf" -ex "compare-sections" -ex "set confirm off" -ex "file pb7
_nowait.elf"`

You'll have to replace /dev/XXXX by the port the blackmagic is connected to

Power on/power off and flash the dso code

`arm-none-eabi-gdb -ex "target extended-remote /dev/XXXXX" -ex "monitor swdp_scan" -ex "attach 1" -ex "mon option erase" -ex "load Dso150.elf" -ex "compare-sections" -ex "set confirm off" -ex "file Dso150.elf"`

Reboot, you should see the splash screen


## Flashing with stlink v2
convert the elf to bin

`arm-none-eabi-objcopy -Obinary pb7_nowait.elf pb7_nowait.bin`

`arm-none-eabi-objcopy -Obinary Dso150.elf Dso150.bin`

`st-flash write pb7_nowait.bin 0x8000000`

`st-flash write Dso150.bin     0x8200000`

