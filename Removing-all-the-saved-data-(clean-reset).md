Unity defaults to keeping it's saved data settings in the Windows registry.  in future versions, a "reset to defaults" option will be added to the sim in order to reset the in-game setting and removed the saved data.  If you need to remove all the saved data for now you can use regedit 

WARNING: Removing, or changing the incorrect parts of the Windows registry can really mess up your system.  Do not do this if you are not comfortable, and make a registry backup to be safe.

In the registry, if you navigate to HKEY_CURRENT_USER\Software\CurryKitten\Quad Sim you will see all the saved settings in there - both for the game (calibration data, joystick mapping, modes, rates etc) and the resolution/quality settings that the game runs at.

If you delete the HKEY_CURRENT_USER\Software\CurryKitten folder in the registry (and anything else under there) while the game isn't running, the next start up will give default values for everything and a clean start.  As of 0.4a there's bug I noticed which will set the mode to 0, if you click on the mode button to set your actual mode before going on.