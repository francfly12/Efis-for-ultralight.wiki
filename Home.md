Welcome to the **Efis-for-ultralight** wiki!

![](https://github.com/francfly12/Efis-for-ultralight/blob/master/images/efis17.png)

This is a light version of an Electric Flight Instrument System (**EFIS**)
Purpose : Display aircraft flight parameters on a single Display.
The project is actually partially finished, as it still needs to get working sensors to feed the display part.
The actual program is developped using **processing** https://processing.org/
It is intended to be run on a **raspberry Pi**. The display will be a **7" Lcd display**, as bright as possible.
The program is designed around an **800x480 pixels** resolution which is the one of the official raspberry display.
The symbology is taken from the one used by a famous aircraft manufacturer, but adapted for the limits and parameters used on a light Airplane. (called ULM, down here)
All symbols are fully functional. Parameters are input to the program using the mouse for testing, but it will use a serial bus transmission in real life.

It is divided in **6 sections**. Each section corresponds to a zone of the screen and to a file (xxx.pde) : 

**Attitude display:** provides pitch and roll attitude sphere. The roll index also provides sideslip indication. There are white indexes and green limits on the roll sphere.
The pitch part also provides limitations and red V bars.

**Speed **scale is here in kilometers per hour, but could easily be adapted to knots. It also shows speed trend (10 seconds target) and speed limits, stall speed, flap speeds, VMO, etc...
(Dont worry about actual values, these are just simulated data.)

**Heading** scale ; It works but there is room for improvement...

**Altitude** , with a rolling drum on the center.
(By the way, I still forgot QNH!)

**Vertical Speed**, using a bar and analog values above 200 ft/min.

A **Data section**, could be used for any information like Flaps position, Engine parameters, text or config warnings. It is actually displaying some data for debugging.

Is it **Smooth** ? Well, it's running pretty good, I am quite happy with the quality. It flickers just a little bit in some conditions. It could also be significantly improved, this is something I can do someday. but I am just a hobbyst.

It is developed with **processing** which is an open source software.

**Important notice**; Take your responsibility. I warn anyone who would like to use it about the fact that this is nothing like a real aeronautic software. We are here in"bricolage" section, it's more for the fun, even if I think to use it someday. Could be used in a home simulator as well. Nothing to do with a real software, because it is not really built, debugged, and tested as it could be. It lacks ruggedness.
Also the hardware is totally different from a real aircraft. A raspeberry Pi runs on an operating system which is not the way an aircraft computer works. But, well, here, I need the Pi, There is no Arduino solution yet for such a display. No watchdog either, no monitoring.  No redundancy...But **It Works**! 

**Installation **: Should be easy ! lots of text hereafter, but nothing tricky.

If you are a newbee to all of this, like I was a few months ago, you need to : 
- Download and install processing for your plateform (win, linux, Mac only)
- Make sure processing is properly installed, run some of their examples before if needed
- download those files to your PC folder where you want to run them
- It should result in a folder where you have 8 files (xxx.pde) plus a folder"data" with two images in it.
- then run the file EFIS1_7.pde and the magic happens !

Well, at first, it goes up and down in any direction, I know, but this is just because I use the mouse as input for many variables.

**Comments **: If you want to edit, some of the comments are in french... much easier for me, plus we need some poetry there. Should not be too hard, that is not chinese, ask me if in trouble with that.
