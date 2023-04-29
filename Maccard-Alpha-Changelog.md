# Maccard Alpha testing
Maccard is currently in alpha testing to select users. If you're redirected here, the changelog is below!
The latest version will always be here at the top.   
It's highly recommended to check out the [Maccard Known Bugs & Notes](https://github.com/Futur3Sn0w/maccard/wiki/Maccard-Known-Bugs-&-Notes) page for more information.

***

### v0.0.10 (~240mb)
> **Note:** This version (un)officially **drops** support for **High Sierra (10.13)**. The app may continue functioning or may cease to open.
Please consider migrating if possible.

    New:
    - Further refined ‘top’ section to match other controls
    - Redesigned settings window
    - Added buttons to open System Settings and Maccard settings
    - Added new setting to toggle the battery widget

    Fixes & changes:
    - Windowlist
      - Should be MUCH more responsive both in taskbar and card modes
      - Flickers a lot less due to reworked window-retrieving function
      - Updates much quicker due to reworked window-retrieving function
    - Battery percentage has returned and should be much more reliable
    - Fixed padding bug on version banner in taskbar mode
    - Refined music controls to match other controls
    - Interactive controls are now dimmed and will light up when hovered
    - Reworked app icon library to be more universal
    - Fixed Firefox app icon bug
    - Apps missing an icon in the app icon library will now show a placeholder icon

### v0.0.9 (~240mb)
    New:
    - Theme toggle icon animates when clicked
    - Media controls now animate when clicked
    - Redesigned menubar icon
    - Version banner; enable or disable from settings
    - 'Top' section has been refined with new Search and Maccard Settings buttons
    
    Fixes & changes:
    - ‘Quit app’ function in an app’s context menu should now work more reliably
    - Opening/switching apps should be more reliable
    - The app should flicker less in card mode when interacting with apps
    - Settings should no longer do anything when clicking it’s windowlabel
    - Fixed rare bug where “oascript” would appear in window list
    - Window names (for debugging) should no longer show on apps
    - Apps in the windowlist are now slimmed down in card mode
    - Taskbar mode
      - Overall more reliable
      - Should now show and hide correctly when launching/relaunching the app
      - Window should now update automatically when closing settings
      - Clicking the menubar icon will now show the context menu instead of hiding the app

### v0.0.8 (~245mb)
    
    New:
    - Taskbar Mode from settings
    - Ctrl+Space to spawn (or hide) the main window under your cursor
    - Added tray-menu option to relaunch the app
    
    Fixes & changes:
    - Fixed trash widget status; click to open Trash
    - Fixed rare bug where “UserNotificationCenter” would appear in window list
    - Fixed settings & refresh button(s) in all menus
    - Padding in the search area is fixed for taskbar and regular modes
    - System info now collapsed by default; hover over Apple to reveal; click to open System Information
    
    Known bugs & notes:
    - It may request a handful of permissions at first launch. Todo: Make it get all perms out of the way at first-launch
    - The app is not signed and therefore will require a rightclick+’Open’ to run for the first time
    - It’s a large app due to the inclusion of the app icon library. This will be fixed by beta release time.
    - Opening the main window from the tray icon sometimes causes the app to flicker
    - Perms are auto-granted Pre-10.14
    - Firefox icon may not show correctly on older systems

### v0.0.7 (~245mb) (37% reduction/0.0.6)
    
    Changes:
    - Reduced overall file size due to compressing app icons
    - Moved system info to top
    - Refined search UI
    - Re-added trash icon
    - Fixed searchbox/bar being nonfunctional
    
    Known bugs & notes:
    - Settings window doesn’t currently open
    - Refresh (app) button(s) currently throw an error
    - Opening the main window from the tray icon sometimes causes the app to flicker
    - Perms are auto-granted Pre-10.14
    - Firefox icon may not show correctly on older systems
    - Padding may be strange in some places due to header changes

### v0.0.6 Alpha (~650mb)
    
    Changes
    - Tray icon now shows, click it or the dock icon to show & hide the main window
    - Right-click the tray icon or within the empty space in the main window to access the app’s context menu
    - Search bar/button now hides the window when clicked
    
    Known bugs:
    - Search button doesn’t currently work correctly
    - Settings window doesn’t currently open
    - Refresh (app) button(s) currently throw an error
    - Opening the main window from the tray icon *sometimes* causes the app to flicker

### v0.0.5 Alpha (~650mb)
    - Fixed Maccard app showing in windowlist
    - Fixed battery not updating on first launch
    - New System widget for displaying current macOS version