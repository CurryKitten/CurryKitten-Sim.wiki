Some radios and controllers have some odd and unexpected settings once you look under the hood.  As I learn more about what controllers are acting odd for people I will add them here.  If you have something weird happen, but solve it, please let me know what your problem was and how you fixed it.

# The Window USB Driver problem affecting FrSky and Jumper Radios
Windows sneaked out a libusb driver update that quietly broke the gamepad functionality of FrSky and Jumper radios.  So if you've got absolutely no response at all (especially if you used to) check out this video from the folks over at Velocidrone who describe the fix in nice detail https://www.youtube.com/watch?v=SDnRSL3rDwM

# FrSky Taranis
Generally speaking, the Taranis series of radios should just plug in via USB and work.  There are a few interesting caveats that I noticed that should be taken into account.

For whatever reason, the OpenTX developers decided to define the USB HID for the radio in such a way that it's recognised as having 8 axis and 24 buttons.  I noticed this when I was testing remapping the controls and so put my yaw on channel 10.  It remapped but then the response was weird... because it was acting as a button.

So make sure that your main stick axis are within channels 1-8.  The "buttons" (we may use these in the sim later) are defined as being "on" if the axis is past the half-way mark, and "off" if it's not.

# USB Dongles / the xx-in-1 sim cables (that use the trainer port)

There seems to be a great deal of variants of this type of device.  They were mostly sold as a way of connecting up to commercially available flight sims which often bypassed the proprietory dongle that came with the software.  You'll see them as 9-in-1, 12-in-1, 22-in-1.  Some of which have a switch to support different software and some which use additional software to do the change.

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Dongle.jpg]]

For use in this Sim, try using the G5 (or above), or XTR/G2/FMS settings (in some adapters one will work and the other won't) which should then be picked up as a joystick.  For some reason, the dongles tend to use channels 1, 2, 3 and 6.  I've no idea what they've got against the numbers 4 and 5, so if you find that only 3 of your channels seem to work, that's why.  These will need to be remapped.

Note: On the release 4.0a code I found that the dongles were creating "phantom" button presses which could jump in and get picked up during the remap before sticks could be moved.  This is fixed in 0.41a

