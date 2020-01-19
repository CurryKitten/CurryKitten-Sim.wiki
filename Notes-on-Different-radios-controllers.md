Some radios and controllers have some odd and unexpected settings once you look under the hood.  As I learn more about what controllers are acting odd for people I will add them here.  If you have something weird happen, but solve it, please let me know what your problem was and how you fixed it.

# The Window USB Driver problem affecting FrSky and Jumper Radios
Windows sneaked out a libusb driver update that quietly broke the gamepad functionality of FrSky and Jumper radios.  So if you've got absolutely no response at all (especially if you used to) check out this video from the folks over at Velocidrone who describe the fix in nice detail https://www.youtube.com/watch?v=SDnRSL3rDwM

# Is there a 2nd HID controller on your Windows system
That's to Marc in the Netherlands for spotting this one.  He was trying to run the sim with both a Spectrum DX5e and a Jumper T8SG on a Windows 10 machine, but the sim was showing the joystick as "Unknown".  This turned out to be because he had an extra HID controller on his system, and disabling/removing this made let the joystick get recognised and the sim working.  He sent me this video that he found that kinda details it https://www.youtube.com/watch?v=5Uib_G7q7EY I struggle to recommend it as it is, with no word of a lie, one of the worst videos on YouTube I've had to endure - but it gets there if you can stand to watch it.

This problem is potentially down to the fact the sim looks for the 1st attached joystick on the system, but if this is somehow being grabbed by a phantom HID controller, this may be going wrong.  I'm opening up an issue to investigate this.


# FrSky Taranis
Generally speaking, the Taranis series of radios should just plug in via USB and work.  There are a few interesting caveats that I noticed that should be taken into account.

For whatever reason, the OpenTX developers decided to define the USB HID for the radio in such a way that it's recognised as having 8 axis and 24 buttons.  I noticed this when I was testing remapping the controls and so put my yaw on channel 10.  It remapped but then the response was weird... because it was acting as a button.

So make sure that your main stick axis are within channels 1-8.  The "buttons" (we may use these in the sim later) are defined as being "on" if the axis is past the half-way mark, and "off" if it's not.

# USB Dongles / the xx-in-1 sim cables (that use the trainer port)

There seems to be a great deal of variants of this type of device.  They were mostly sold as a way of connecting up to commercially available flight sims which often bypassed the proprietory dongle that came with the software.  You'll see them as 9-in-1, 12-in-1, 22-in-1.  Some of which have a switch to support different software and some which use additional software to do the change.

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Dongle.jpg]]

For use in this Sim, try using the G5 (or above), or XTR/G2/FMS settings (in some adapters one will work and the other won't) which should then be picked up as a joystick.  For some reason, the dongles tend to use channels 1, 2, 3 and 6.  I've no idea what they've got against the numbers 4 and 5, so if you find that only 3 of your channels seem to work, that's why.  These will need to be remapped.

Note: On the release 4.0a code I found that the dongles were creating "phantom" button presses which could jump in and get picked up during the remap before sticks could be moved.  This was fixed in 0.41a

# Jumper T8SG
You should set up a model that uses the USBHID protocol.  Oliver kindly made this video describing how you should set up your radio https://www.youtube.com/watch?v=sSoX4hyvnXA (he didn't know at the time that you could reverse the channels on via the Radio Calibration screen on the sim - but doing it in either the Sim or the radio will work the same)
