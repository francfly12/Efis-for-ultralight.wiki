Welcome to the Efis-for-ultralight wiki!

![](https://github.com/francfly12/Efis-for-ultralight/blob/master/images/efis17.png)

This is a light version of an Electric Flight Instrument System (EFIS)
Purpose : Display aircraft flight parameters on a single Display.
The project is actually partially finished, as it still needs to get working sensors to feed the display part.
The actual program is developped using processing https://processing.org/
It is intended to be run on a raspberry Pi. The display will be a 7" Lcd display, as bright as possible.
The program is designed around an 800x480 pixels resolution which is the one of the official raspberry display.
The symbology is taken from the one used by a famous aircraft manufacturer, but adapted for the limits and parameters used on a light Airplane. (called ULM, down here)
All symbols are fully functional. Parameters are input to the program using the mouse for testing, but it will use a serial bus transmission in real life.