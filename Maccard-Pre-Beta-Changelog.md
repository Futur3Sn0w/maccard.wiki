# Maccard Pre-Beta testing
Maccard is now in the pre-beta stage. If you're redirected here, the changelog is below!
The latest version will always be here at the top.   
It's highly recommended to check out the [Maccard Known Bugs & Notes](https://github.com/Futur3Sn0w/maccard/wiki/Maccard-Known-Bugs-&-Notes) page for more information.

***
### v0.1.1 (~240mb)

    New:
    - Complete rework of app-launching backend
    This is experimental so there still will be bugs!  
    - Apps should quit & launch quicker
    - It’s possible to switch between app windows by clicking on them in
    - Clicking an app with minimized windows will un-minimize the most recently minimized one
    - Clicking an app with hidden windows will un-hide the most recently hidden one
    - Clicking an app with open windows will bring the most recent one to the front

    Fixes & changes:  
    - The Finder quicklaunch icon will now switch to any open windows before opening a new one.  
    If there are no open windows, a new window with the user’s home folder will open.
    - Toggling the dock will now set it to 38px when restored
    - Taskbar mode should now properly be immobile; it was possible to move it sometimes in previous builds
    - Reworked code for opening the Trash; should work much more reliably

### v0.1.0 (~245mb)
> **Note:** Remove Maccard Alpha before installing Pre-Beta.

    New:
    - Manually toggle the macOS dock with a new button in settings
    - Settings toggles now follow system accent color
    - Updated version banner to include pre-beta branding

    Fixes & changes:
    - Refined widgets to be more uniform
    - Patched the windowlist to show vscode
    - Refined controls in settings
    - Settings toggles/controls now update their respective function on click
    - Reworked the dock hiding/showing function to improve performance
    - Removed system settings shortcut from ‘Top’ area due to redundancy