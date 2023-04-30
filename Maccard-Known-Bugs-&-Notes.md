## Notes:
- Maccard is only compatible with **macOS 10.14 Mojave or later**
- Maccard is a large app due to the inclusion of the app icon library
- Maccard is not signed and may require a rightclick+’Open’ to run for the first time
- Maccard may request a handful of permissions at first launch.   
Todo: Make it get all perms out of the way on initial launch
    - Perms are auto-granted Pre-10.14(?)
- The main window may flash briefly when launched
- The current media controls are placeholders and work as media keys (F7-F9)
- Electron-based apps won’t show in the windowlist.   
Apps like VSCode, Discord and more may be affected by this.
- [x] (**Fixed in v0.0.10**) Battery percentage is currently disabled (charging status may still show)

## Known bugs:
- [ ] Opening the app from the tray icon sometimes causes the main window to flicker
- [x] (**Fixed in v0.0.10**) Firefox icon doesn’t show correctly on some systems
- [ ] Trash may an incorrect status on some systems
- [ ] Apps that don’t have an icon in the icon library will have a placeholder icon.