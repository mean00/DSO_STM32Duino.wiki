/!\ Available only in git head as of Feb 2021

If you have made the usb mod, you can control the DSO150 through the usb interface
There is some samples scripts in python3 in the pyUsb folder
Those scripts are demo code with the following goals : 
* pySerial_getInfo.py : Retrieve & print the firmware version
* pySerial_setTimeBase.py : Set and Get the timebase to all possible values
* pySerial_setVoltage.py : Set and Get the voltage range to all possible values
* pySerial_setTrigger.py : Set & Get the trigger mode (Rising/falling/both/none) to all possible values
* pySerial_setTriggerLevel.py : Set and get the trigger value
* pySerial_setArmingMode.py  : Set and get the arming mode (continuous, single shot)
* pySerial_capture.py : Ask for a capture and save it as output.csv file
* pySerial_draw.py : As for the current data in the DSO, display it on screen and save it as output.png

These are all demo code, i'm not good at python.