## USB vs Vanilla
The code can be built for 2 versions :
1.  Vanilla : Using the default hardware, the rotary encoder is unresponsive, because the rotary encoder pins are shared with the screen. When the screen is refreshed, you lose some rotations.
2.  USB : In that setup the rotary encoder is connected to the uart PINS (RX/TX) and usb is activated

If you can do the mod, the usb version is much better.

See here for details : [blog](http://goingbacktoelectronic.blogspot.com/2019/01/dso-shell-rewired-rotary-encoder-buttons.html) and [blog2](http://goingbacktoelectronic.blogspot.com/2019/01/dso-shell-micro-usb-mod.html)

NB: I added on top of that a small hw debouncer for high speed rotary movement, not really needed for low speed

