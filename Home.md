# Welcome to the CurryKitten FPV Quad Sim wiki!

# What is this ?
The CurryKitten Sim is a game/simulation for flying FPV racing-style quadcopters.  It's completely free and is designed to run on lower spec machines so everybody gets to try out FPV flying.

This Sim runs on Windows, MacOS & Linux.  Windows and Mac are 64-bit only, there are 32 & 64 bit versions for Linux

# What's FPV ?
FPV is First Person View. In real life, this involves wearing a pair of video goggles which shows live video from the camera on your quadcopter.  In the simulator, your monitor becomes your goggles, and your joystick (or RC radio) your transmitter.

# Starting the Sim
When you launch the Sim, you'll see a dialog box

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Startup-dialog.jpg]]

You can select your desired resolution, the graphics quality and whether to run in full-screen or not.  For the best experience, you'll want the sim to run at the best frame rate possible.  If the sim isn't running fast enough, try reducing the graphical quality and/or the resolution until you are running smoothly.

# Issues on MacOS Catalina
Apple seems to be attempting to turn a desktop PC into an iPhone with Catalina and actively stops any app dead that it doesn't come from it's own app store.  To run on Catalina there are a few hoops to jump through, but can be sorted out quite quickly.  Doru Muntean kindly made a video for me that shows the process, you can view it here https://www.youtube.com/watch?v=GvFqKVIsHO4

# The Main game display

The game starts with your quad on a landing map, ready to fly.  There are just a few details to note - in the upper right corner you'll see the settings for your RC Rate, RC Expo, SuperRate and Camera angle.  The rates are based around how a Betaflight based flight controller would interpret them.  If you don't know what these are, then don't worry for now - I will (eventually) be including some suitable rates for beginners.

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Game-view.jpg]]

The camera angle is likely to be used by everyone.  In order to fly forwards, a quad also tilts forward which will result in the camera pointing more towards the ground, so pilots tend to tilt their cameras up between 20 and 40 degrees (depending on the type of flying they are doing)  If you are flying for the first time, then build up gently.  Start out between 0 and 10 degrees until you get the hang of flying.

# The Pause Menu

You can pause the game at any point by hitting the Escape key.  From here, use the mouse to select one of the options - including quitting out of the game.  You can also resume the game by hitting Escape from this menu

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Pause-Menu.jpg]]

# Radio / Joystick setup

A fundamental part of playing this game is being able to control your quad.  We won't go into the theory of how to actually fly here, but instead, talk about the setup of your Radio or Joystick.

Although gaming joysticks/gamepads are supported - you will have the best experience using a proper RC radio transmitter.  The game was built and tested using FrSky Taranis radios - a very popular choice in FPV.  But any RC radio that will connect to your PC and appear as a joystick should work

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/taranis.jpg]]

If you are using a radio that runs the OpenTX firmware (like the Taranis or Jumper radios) it's worth updating to OpenTX 2.3+ as a code change went in at this level which greatly improves the resolution of the sticks when used as a joystick.

# Notes specific to using an RC transmitter

The channel order for your radio, or the RC channels used in your stick is not important as this can be remapped - although with most radios this will tend to be channels 1-4.  You'll need to setup a model with a basic mix for Aileron/Elevator/Throttle/Rudder.  Trims should be set to neutral, weights and offsets should be the defaults.  No dual rates, expo, or curves should be used.  If it's possible to turn off your internal transmitter when using the sim, then this is recommended.

The game supports modes 1-4 (click on the mode button to cycle through them) You may need to remap your controls (explained later) if you do change your mode.

# Notes specific to using a gaming controller

Using a gaming controller is an excellent way to have a go at flying in an FPV simulator without having to invest money in buying a radio, and seeing whether FPV is something you might want to try in real life.  The only issue with using a typical game controller (when I developed this I used a PS4 controller to test it out) is with the sticks themselves.  A typical RC radio has longer sticks with much more travel in them than a gamepad.  This allows the user much more finesse and better, more accurate control.  Also with a radio the throttle stick (the default is the left stick Y-axis) doesn't spring back to the centre - which again allows more accurate control.  I have tried to make things easier by adding another option though 

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Gamepad-setup.jpg]]

I felt that the sprung throttle was the biggest issue on a gamepad, so I've added an extra stick type (if you click on the word next to "STICK TYPE" it will toggle between Radio and Gamepad)

Using the stick type of radio will treat your joypad as a traditional radio.  You should start with this and see how it feels - but if you've never flown a quad before, then bear in mind it's going to be tricky anyway :)  If you fly using the mode Gamepad, then this will treat the centre of the throttle stick as 0, so if you relax your stick then you'll always be coming off the throttle.  In my testing it felt easier to push the stick up when you wanted more power than it was to have to pull it below the sprung centre when you wanted to descend.

If the controls feel like they don't seem natural to you, then try one of the other modes.  In RC mode 2 is the most popular of the modes, followed by mode 1.  I've yet to meet anyone who flies modes 3 or 4, but I'm told they exist.  Should you change modes you'll most probably need to remap your controls.

You'll also want to change the sensitivity of the sticks - as you won't have the resolution of the stick on a radio.  At some point they'll be some pre-configured rates for this, but for now in the main screen start off by setting SuperRate to 0.3, RC Expo to 0.4 and RC Rate to 0.5

# How to Remap your controls

Should you want to change modes, or perhaps you yaw when you expect to roll... or indeed to have no response at all from one stick - you'll want to remap your stick.

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Calibration.jpg]]

The Radio / Joystick Setup screen gives you a visual representation of your sticks - with the blue circles acting as the stick poistions.  If any of the sticks seem to respond backwards then you can reverse the controls by clicking on the axis name (i.e on Yaw/Throttle/Pitch/Roll) The axis name you click on will display with the additional text of "(R)" to let you know that channel is reversed.

To remap the controls completely, stick on the REMAP CONTROLS button.  This will prompt you to move each stick in turn in order to recognise which stick, or channel on your controller to use.  It will fail if it doesn't detect the stick movement within 5 seconds.  In order for a stick to be detected as moved, this stick must be moves at least 70% of it's axis.  Should it go wrong, or you move the wrong stick, you can, of course, simply click on the REMAP CONTROLS button and do it again.  These setting get saved when you quit the game, so you shouldn't have to repeat it.

# Joystick Calibration

I should point out that in all the controllers I've used so far, I've never actually needed to calibrate anything - and so if you joystick looks good and the blue circles move as they expect to, then skip this step - it's not needed.

Should you face the problem of the centre points being off, or any other aspect of the control not quite being right, then use this option.

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/control-remap.jpg]]

Clicking on the CALIBRATE STICK button will start the calibration process, and it's important to go all the way through.  You sill see a prompt to firstly move your stick for a specific control, along with a 5 second counter.  In this 5 seconds you just need to move your stick between it's minimum and maximum position.  Feel free to do this more than once within the time limit - just as long as you hit that min and max value it will get these settings.  After this first 5 seconds, you'll be asked to centre the stick.  In most cases this is just a case of releasing the stick to let it spring back to centre and then wait 5 seconds for the timer to expire.  The only exception is the throttle stick where the centre point isn't relevant.

The game will prompt you to calibrate each of your controls in turn and once complete this information will be saved so you shouldn't have to repeat the process.

# Keyboard controls

All flying must be done with a joystick of some kind, but there are keys that control other functions.  These are listed in the Keys & Instructions page.

[[https://github.com/CurryKitten/CurryKitten-Sim/blob/master/Wiki/Keys.jpg]]

Of most use for players are the adjustment to rates and camera angle, and resetting you quads position should it get stuck.  Showing the debug info will show the gavity value and throttle multiplyer on the main game screen.  Although gravity is a constant in the world and the Unity game engine seeks to emulate this, my initial testers and myself decided that things felt to "floaty" with the gravity at 1.0.  So I've increased it to what feels right.  The throttle multiplyer, similarly changes how much potential thrust the quad has - and if you do alter gravity then you will need to change the throttle multiplyer as well.  Feel free to mess with these but if you do go wild with them, it can break the feel of the game.  I'll add better presets in later versions.

# Known Issues / Features to be added

You can go and check the issues page of the repository to see what's known about and what's coming up.  But as of this version, in terms of bugs to squash we mainly need to do some bounds checking - making sure the player can't glitch through the floor, or fly out of the area (which you can easily at the moment)

In terms of features to add, the list is longer.  The game was designed primarily with the idea of helping people to start flying so some of the most important features are the lessons, but we have picked up more via feedback from users.

Current feature list (in no particular order)

* Let the User fly in Line of sight as well as FPV
* Add sound effects (motor noise, crashing sound as you hit stuff etc)
* Add flying lessons (demonstrate how to do a manoeuvre and allow the player to copy)
* Increase the camera angle and simulate the lens distortion in a typical FPV camera
* Add "drone" vehicles to chase: a car, another quad, a plane
* Gamification - Knock the beach ball into a goal, stuff like that
* Networked play - It's more fun to fly (even virtually) with friends



 



 