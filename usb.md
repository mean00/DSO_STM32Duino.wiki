## USB vs Vanilla
The code can be built for 4 versions :
1.  Vanilla : Using the default hardware, the rotary encoder is unresponsive, because the rotary encoder pins are shared with the screen. When the screen is refreshed, you lose some rotations.
2.  USB : In that setup the rotary encoder is connected to the uart PINS (RX/TX) and usb is activated
3. Vanilla + GD32F303
4  USB + GD32F303

**/!\ Warning version **>= 1.05 are now using PB14 and PB15 which were not used and easily reachable on the board.

The GD32F303 is much better : 
* Running at 96 Mhz it is almost twice as fast
* The ADC frequencies have more values, giving better sampling without dropping/duplicating samples


If you can do the mod, the usb version is much better. The rotary is now responsive.

See here for details : [blog](http://goingbacktoelectronic.blogspot.com/2019/01/dso-shell-rewired-rotary-encoder-buttons.html) and [blog2](http://goingbacktoelectronic.blogspot.com/2019/01/dso-shell-micro-usb-mod.html)

NB: I added on top of that a small hw debouncer for high speed rotary movement, not really needed for low speed

