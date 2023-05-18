# Maccard Pre-Beta testing
Maccard is now in the pre-beta stage. If you're redirected here, the changelog is below!
The latest version will always be here at the top.   
It's highly recommended to check out the [Maccard Known Bugs & Notes](https://github.com/Futur3Sn0w/maccard/wiki/Maccard-Known-Bugs-&-Notes) page for more information.

***
### v0.4.2 (~233mb) Final Pre-Beta Update
    New:
    - Settings
        - Sub-labels describing what the option does
        - New ‘About Maccard’ page with changelog and project links
        - Tab buttons now have a small icon

    Fixes & changes:
    - Fixed first-launch defaults:
        - Media player will now use ‘keys’ option
        - Area labels shown
    - Fixed issue with widgets not snapping after scrolling
    - Fixed bug with windowlist items not being right-clickable
    - Fixed bug where window wouldn’t refresh on ⌘+R
    - Reworked show/hide window commands to be more reliable

### v0.4.1 (~233mb) 
    New: 
    - Settings
        - New ‘Updates (Beta)’ tab
            - Added for upcoming Github releases
            - Enables in-app checking for & downloading updates
        - Media player options
            - ‘Expand media player’ option has been reworked to show the full media player in Card layout
            - ‘Stretch’ option in settings has been renamed to ‘Expand’ to reflect above change
        - Added underlying structure for autohide (not yet available)
        - Padding and layout tweaks

    Fixes & changes: 
    - Fixed bug with Locations area opening the folder’s icon instead of the actual folder
    - Further reduced app icon library size
    - Updated jQuery to v3.7.0

### v0.4.0 (~260mb)
    New:  
    - (Beta) Areas
    Swipe through different ‘areas’ of your Mac, from running apps to pinned folders and more.
      - Swipe left/right in card mode (up/down in taskbar mode) to view other areas
      - Drag a folder from your Mac to the new Pinned Locations area to pin it for easy access
      - Right-click a folder and select remove to unpin it
      - The area’s label will appear to the left in taskbar mode
    - Settings applet gets an overhaul:
      - New design based on macOS Ventura System Settings app
      - Tabs for different parts of Maccard
      - Persistent button for toggling macOS’ dock

    Fixes & changes:  
    - Areas
      - Areas now have a translucent background to better distinguish them from the background
      - In card mode, the min-height has been increased to fit more items by default
      - QuickLaunch is combined with the applist for a more seamless look in card and taskbar modes
    - Settings:
      - New option to enable/disable Area labels
      - New option to stretch the media player background to fit the current layout
    - Fixed an issue with pinned apps being unable to show context menu
    - Fixed an issue with some glyphs & symbols not appearing when offline

### v0.3.1 (~240mb)

    Fixes & changes:
      - Fixes for search area (search, sysinfo, settings)
      - Window should resize much more smoothly in various instances
      - Removed redundant Window context menu (right-click the tray for the same options)

### v0.3.0 (~240mb) 
    New:
    - You can now drag and drop to rearrange your pinned apps. They will save automatically!
    - You no longer have to right-click to quit a running app. Just hover over it and click the ‘X’
    - Added storage widget; displays startup disk name and percentage of available storage
      - Note: This version of the widget shows the /dev/disk# instead of the friendly name. This will be changed in a later update.

    Fixes & changes:
    - Fixed volume slider opening the current media app on mouseup
    - Fixed context menu on currently open pinned apps
    - Temporarily removed VLC option from media players (will return in future update)
    - Refined taskbar windowlist
    - Refined light & dark mode colors to be more uniform with better contrast
    - Revised search area:
      - Renamed ‘Hide system info’ to ‘Classic search layout’ (Collapses into  so you can still access ‘About This Mac’)
      - Settings button now shows gear instead of ellipsis
    - Revised widgets area:
      - New header bar; click ‘expand’ button to show all widgets
      - Now expanded by default in card mode
      - Scroll to view other widgets without expanding

### v0.2.1 (~240mb)
    New:  
    - Clicking on the battery widget will now open Battery/Energy Saver preferences in system settings
    - Clicking on the system information button will now open About This Mac

    Fixes & changes:   
    - Running apps that are pinned will now only show in quicklaunch (with a white border running indicator)
    - Media controls:
      - Player controls selected app now instead of just activating system controls
      - New: scroll up or down on the player to switch between controls, track info, and system volume!

### v0.2.0 (~240mb)

    New:  
    - You can now select a media player in Settings:
        - Play/pause button will change when selected player is played/paused; will update in the background
        - Selected player’s icon will appear in the media controls section, click to open the player
        - In taskbar mode, the entire player will animate when clicked, and clicking anywhere (outside of media buttons) will open the selected player
        - Selected player will not appear in windowlist
        - If you have ‘Use as media keys’ selected, the player will revert to the old behavior (just displays play button; no song info available)
    - You can now make the app ‘always on top’ in Settings:
        - Only available in card mode
        - The app may briefly flash when defocused (i.e., when you click off of the main window)
        - When switching from taskbar mode, the card appears in the bottom-left for you drag anywhere on screen
        - Some actions within Maccard will hide its main window even when pinned to top. This is intentional.
    - You can now hide System Information in Settings:
        - Hides the apple logo with your OS info
        - Enables the older (v1) ‘top’ area design
    - Trash widget now shows the trash status in the icon (outlined when empty; solid when full)

    Fixes & changes:  
    - Fixed some padding and general layout tweaks have been made to make things look+act better
    - Fixed some issues with horizontal overflow in taskbar mode
    - Fixed bug where ‘Running apps’ label would still show when no apps are listed
    - Added more blacklisted system apps (CoreLocationAgent, Spotlight, etc)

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