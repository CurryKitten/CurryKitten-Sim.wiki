[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/051-radiosetup.jpg]]

The Radio / Joystick setup page is where you can setup your radio, or joystick, make sure it's working and remap the controls to suit the mode you like to fly in.

# Connecting your RC Radio to your computer
This is the best way of connecting to the sim.  An RC radio offers a far better flying experience than a traditional joypad due to the length and travel of the sticks.

## - Connect Directly with a USB cable
Many of the newer RC radios have a USB connection that can work both as a way of access your radios internal memory (or memory card) or allowing the radio to act as a USB joystick.  Popular radios that have this capability include the FrSky Taranis range and the Jumper series.  For additional notes on connecting specific radios, see [[this page|Notes on connecting specific radios]]
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/taranis.jpg]]

## - Connecting via a trainer port to a "USB Dongle"
For radios without a USB port, many will have a trainer port of some kind.  This can normally be attached to a USB Dongle that will, again, act as a USB joystick and translate your stick inputs into joystick movements.  There is a huge variety of these USB dongles, and some are better than others.  Please see [[this page|Notes on connecting specific radios]] for some additional information about using them.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Dongle.jpg]]

## - Using a flight controller
If you have a flight controller on Betaflight 3.4 or above which has at least an F4 processor, then you can make a very quick change in Betaflight to allow you to use it as a USB joystick.  There is a little setup, and you'll need to have a receiver attached so your radio can talk to it, but you get good stick resolution and you don't have to tether your radio to your computer, so it's quite a good option.  Once again, see [[this page|Notes on connecting specific radios]] for information on how to set this up.

# Setting up your Radio ready to use in the sim
Once you have your radio connected to your computer, using whatever means you have available, the name of it should appear under the "Radio/Joystick" title.  Depending on the type of radio, and the connection method you are using, it won't always be obvious.  For example, whilst a FrSky Taranis Joystick will appear as "FrSky Taranis Joystick", USB dongles appear as all manner of titles such as "Saili Simulator", "PPM" and simply "Unknown".  Whilst an F4 flight controller may appear as "STM32 Virtual Comport in FS mode".  If your joystick doesn't appear, but you also see the text "(Alternate Joystick detected)" under the joystick name, then it may indicate that your joystick isn't seen as the primary joystick on your system.  in which case read down further on this page to "Multiple joysticks".

## - Creating and setting up a model on your radio
Depending on the type of radio you are using, you should create a model in the normal way, but you should turn off any internal or external RF module if possible.  In OpenTX firmware this would look similar to the following picture.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/047-modulesetup.jpg]]

Your mixes should be setup as normal, we will use channels 1-4 for basic control inputs and two additional channels assigned to switches if you want to be able to assign the Flip and Reset commands to a switch.  2 position switches are recommended for this, and momentary switches work best.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/047-mixscreen.jpg]]
It's important to make sure you don't have any trim applied, dual rates, or expo as this can all be setup in the sim.

## - Checking that the sticks respond
The virtual radio displayed on the screen will show your stick movements.  In many radios this will work straight away, but on others you may find that your physical stick movements to not correspond to the virtual sticks, or that some controls don't respond at all.  This is a simple case of radios using  slightly different ways of talking to a host computer.  If all of your control respond correctly, then you are set - no need to do anything else.  If this doesn't happen, you need to do "Calibrate Sticks" but first check that the Mode you fly in is set correctly.

## - Mode Setting
The sim defaults to using mode 2 in flight, but will support modes 1-4.  To change the mode, simply click on the "Mode 2" text and it will change to mode 3, 4 and then loop around to Mode 1.  If you change the mode, odds on you will at the very least need to use the "Remap Controls" option, but you may also need to "Calibrate Sticks"

## - Calibrate Sticks
If any part of your control input doesn't work when you connect your radio, the "Calibrate Sticks" option should be your first port of call.  When you click on it, the Sim will ask you to perform 2 basic procedures.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/051-calibration-all.jpg]]
Firstly you will be asked to centre all your sticks.  You have 5 seconds to do this - when the timer hits 0, it takes the position the sticks are in as the centre point.  After the setting the centre point, you'll be prompted to "Move all sticks around" - this time with a 10 second timer.  
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/051-calibration-all2.jpg]]
What you are being asked to do is move all your sticks to their full extents and any switches you want to use back and forth.  The easiest way of doing this is to move both sticks in full circles a few times and click your switches on and off.  When the timer reaches zero, your sticks should be calibrated.  However, this won't fix the mapping of your physical sticks to the virtual sticks on-screen.  For this, use the "Remap Controls" option.

## - Remap Controls
This is the option to use (after going through the calibration) if your sticks don't match what the on-screen sticks are doing, or any controls appear to be missing.  Once you click on the "Remap Controls" button it will start to prompt you to move your sticks for each control.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/051-remap.jpg]]
When you are asked to move a stick, for example for "Pitch" move the stick you wish to use for your pitch input all the way forward.  In the case of a mode 2 radio, you'd move your right stick.  You are given 5 seconds to move the desired stick, and once the stick's movement is detected you'll see a "Control Reassigned" message, and the Sim will prompt for the next control input.  This should have all your physical sticks assigned to the correct on-screen sticks, but if the controls are responding in the opposite direction to what you expect, then you can reverse them in the Sim.  If for any reason, your stick wasn't detected when you attempted to remap, then you should take a look at the Radio Debug screen to help determine what might be wrong.

New in 0.46b is the ability to map switches to the Flip and Reset commands.  You'll be prompted to flick a switch for each command during the remapping.  This does need to be an axis control, rather than a button (on a Taranis channels 1-8 represent axis controlls, and in channels about 8 everything is a button!)

New in 0.49b is the ability to fly a plane.  In order to support typical RC controls, the ability to use a pan/tilt camera attachment is available.  During the remap controls you'll be prompted for a pan and tilt control.  Typically, radios with slider controls, or potentiometers work best.

## - Reversing a control
Once again, radios are odd things, and the mapping of the stick inputs and the direction they go in once connected to a computer are seemingly quite random.  It's very simple to reverse controls of any of the stick inputs in the sim.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/051-reverse-throttle.jpg]]
Just click on the text of the input you want to reverse.  In the above screen, we've reversed the throttle control by clicking on "Throttle".  This now shows as "Throttle (R)" where the "(R)" indicates it's reversed.  To un-reverse the Throttle input, we can just click on it again.

## - Deadzone adjustment
New to 0.47b is the ability to adjust the DeadZone of your controller
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/051-radiosetup.jpg]]

The DeadZone is the percentage amount of movement from the stick centre that is treated as zero movement, or still centred.  It's pretty important in the case of gamepads like Xbox and Playstation as the sticks on these controllers are pretty loose and there's a lot of play in them.  A proper RC radio is much more accurate thought and the default DeadZone of 10% is often too much for them.  A lower DeadZone will make your sticks feel more responsive.

The way to work out if your DeadZone is low enough is to put it to zero and start flying.  Put the quad in forward flight with the throttle on a let go of the sticks.  The quad shouldn't drift to one side or another.  If it does, try raising the DeadZone a few % and try again.

## - Debugging with the "Show Radio Debug" option
If something isn't working as it should do, the "Show Radio Debug" option is there to help you visualise exactly what all your sticks, switches, and other RC channels are doing... or at least appear to be from the point of view of the sim.  If you click on it, you'll see the following screen -
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/0.46b-radiodebug.jpg]]
This screen shows you the state of the first 8 axis, and the first 8 buttons.  You are probably wondering about why buttons are mentioned, as most radios will either have sticks and 2 or 3 position switches, but no buttons.  This is simply how a radio is represented to a host computer.  For example, a FrSky Taranis when acting as a USB joystick has 8 axis, and 24 buttons - which correspond to the RC channels.  In other words, if you were to allocate your throttle to channel 10 on your radio, then it would appear only as a button on the sim and not be of much use.

The debug screen also shows the current state of what controls are allocated against which axis.  Obviously, if you see your stick movements against an axis which doesn't have a control against it, then you'll need to remap your controls.  In order to remap a control, the stick must move to at least 70% of the axis, hence the need to calibrate **BEFORE** using the "Remap controler" option

# Setting up a Game Controller
Game controllers are fully supported by the Sim, and are a great way of having a (virtual) go at FPV before investing in a proper RC radio.  The only issue with using a typical game controller are with the sticks themselves.  A typical RC radio has longer sticks with much more travel in them than a gamepad.  This allows the user much more finesse and better, more accurate control.  Also with a radio the throttle stick (the default is the left stick Y-axis) doesn't spring back to the centre - which again allows more accurate control.  In order to make this more accessible to player with gamepads, we've added the "Stick Type" option.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/043-Gamepad%20mode.jpg]]
I felt that the sprung throttle was the biggest issue when using a gamepad, so I've added an extra stick type (if you click on the word next to "STICK TYPE" it will toggle between Radio and Gamepad)

Using the stick type of radio will treat your joypad as a traditional radio.  While you are welcome to try this out, I've found that using the stick type of "Gamepad" much easier.   If you fly using the mode Gamepad, then this will treat the centre of the throttle stick as the zero point (or no throttle), so if you relax your stick then you'll always be coming off the throttle.  In my testing it felt easier to push the stick up when you wanted more power than it was to have to pull it below the sprung centre when you wanted to descend.

Because the sticks on a gamepad are shorter, it's also very useful reduce their sensitivity.  We start the Sim, by default on a low rate which will help the first timer, but it's also recommended to visit the [[Flight Assist Menu|Flight Assist Menu]] to select the Gamepad version of this beginner rate as well.

Whilst gamepads are supported, and due to their popularity are well known to the game engine, it doesn't mean that the stick mapping is likely to be correct, although there is often no need to calibrate.  If your physical sticks don't match the on-screen movement of the virtual sticks, then follow the instructions for "Remap controls" and possible the "reversing controls" in the "Setting up your radio" section 
 
# Coping with having Multiple joystick detected
Whilst it might seem odd to have multiple joysticks connected to a PC (the days of multiple friends huddled around a single computer each with a joystick in hand seems long gone) sometimes other devices are detected as joysticks by the host operating system (mainly windows) in which case you'll want to make sure that your stick is selected by the sim.  If multiple joysticks are detected, you'll see the text "(Alternate joystick detected)" under the name of the current joystick.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/043-Radio%20Alternate%20stick.jpg]]
If the name of the joystick/radio is the one listed, then there's no need for any further action, but if your joystick doesn't seem to be the current one, click on the "(Alternate Joystick Detected)" text, and you'll be presented with a drop -down list of the joysticks that are detected on your PC.
[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/043-Radio%20choose%20alternate%20stick.jpg]]
Simply select the radio you are using.  You may need to calibrate, and remap the controls of this joystick, but once selected from the drop-down list it will be saved as your preferred joystick and so will be automatically selected in subsequent sessions.


