Some radios and controllers have some odd and unexpected settings once you look under the hood.  As I learn more about what controllers are acting odd for people I will add them here.  If you have something weird happen, but solve it, please let me know what your problem was and how you fixed it.

# FrSky Taranis
Generally speaking, the Taranis series of radios should just plug in via USB and work.  There are a few interesting caveats that I noticed that should be taken into account.

For whatever reason, the OpenTX developers decided to define the USB HID for the radio in such a way that it's recognised as having 8 axis and 24 buttons.  I noticed this when I was testing remapping the controls and so put my yaw on channel 10.  It remapped but then the response was weird... because it was acting as a button.

So make sure that your main stick axis are within channels 1-8.  The "buttons" (we may use these in the sim later) are defined as being "on" if the axis is past the half-way mark, and "off" if it's not.