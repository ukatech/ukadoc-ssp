# Settings: General

This page explains the General page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

Use this page to configure SSP-wide settings.

## Settings

- **Automatically check for SSP updates**<br>
  Automatically checks for SSP updates. This checkbox has three states.

  - When checked, updates are downloaded automatically and installed automatically the next time SSP starts.
  - When gray (showing a horizontal bar), SSP asks whether to install an update when one is available.
  - When unchecked, SSP does not check automatically.

  SSP checks every 24 hours, starting when the ghost is able to talk. This setting also applies to update checks for SSP language packs.

- **Associate files with SSP**<br>
  Associates files such as NAR (Nanika ARchive, a package file for ghosts, shells, and other content) with SSP, allowing you to install them by double-clicking them while SSP is running.<br>
  Normally, leaving this ON should not cause any problems, but turn it OFF if you also use another "Nanika" implementation or do not want the registry modified. It is OFF by default.

  This checkbox has three states.

  - When checked, SSP associates files and registers an SSP shortcut in the Start menu, as well as the SSP name and icon shown in Windows notifications.
  - When gray (showing a horizontal bar), SSP does not associate files (and removes any existing associations), but registers the Start menu shortcut and the notification name and icon.
  - When unchecked, SSP does not register any of these and removes any existing registrations.
- **Always show the uninstall menu**<br>
  Normally, the menu is controlled by the ghost's settings, but turning this ON always displays the button for uninstalling the ghost.
- **Always show the system tray icon**<br>
  When unchecked, the system tray icon is displayed only when the ghost is minimized.<br>
  It is generally best to leave this ON unless you have a problem such as limited system resources.
- **Show README on installation**<br>
  Displays the ghost's user manual when installation is complete.
- **Register hotkeys**<br>
  Sets whether to register always-active hotkeys beginning with Ctrl-Shift. The registered hotkeys are **Ctrl+Shift+Enter** to minimize the ghost and **Ctrl+Shift+Delete** to close the balloon.<br>
  Turn this off if it conflicts with other software.
- **Show transparent status window**<br>
  Displays a MATERIA (Ukagaka)-style status window at startup.<br>
  This feature originally started as a 2015 April Fools' joke.
- **Scan for viruses \[Win10 and later\]**<br>
  Scans for viruses before placing new data during network updates and installations. If a problem is detected, the installation or update immediately fails with an error.<br>
  This feature is available only on Windows 10 and later. On systems where it is unavailable, this checkbox is grayed out and cannot be changed.
- **Enable developer features \[Use with caution!\]**<br>
  Enables features for ghost developers, such as unlocking certain restrictions and displaying errors.<br>
  Using these features inappropriately may cause ghost features to malfunction or reveal internal information that could result in major spoilers.<br>
  Normally, leave this OFF.

  The first time you turn it ON, a confirmation warns you to be prepared for major ghost spoilers and similar issues. Select "Yes" to turn it ON and apply the following recommended settings for developers at the same time.

  - Turn ON "Create update files or NAR when a folder is dropped"
  - Turn ON "Hide when the surface does not exist"
  - Turn ON "Use a version control tool for updates when available"
  - Set "Notify of errors at or above level" to "3.Warning"
  - Turn OFF "Use exception handler"

  These settings are on the [Development/Other](dev.md) page of Preferences.

  When ON, "Development/Other" appears in the Preferences page list. When turned OFF again, "Development/Other" disappears from the list.

### Dark mode

Displays dialogs in dark mode (a dark color theme). You must restart SSP for changes to take effect. This option is unavailable if your OS does not support dark mode.

- <strong>Automatic (OS setting)</strong>: Switches dark mode according to the OS settings. This setting is normally suitable.
- **Always dark**: Always uses dark mode for display and operation.
- **Always light**: Always uses normal mode for display and operation.

### Sensor/location information use

Sets whether SSP may use information from sensors on your PC (mainly light sensors and accelerometers on laptops and tablets) and location information (such as GPS/WiFi triangulation).<br>
SSP itself does not leak this information by sending it externally or through similar actions.

- <strong>Enabled (OS setting)</strong>: Uses all sensors and location information according to the OS settings.
- **Except location**: Uses sensor information only, excluding location information.
- **Disable all**: Does not use any sensors or location information.

### Tablet mode switching

When tablet mode is enabled, the right-click menu items are spaced further apart, and other behavior is adapted for tablets.

- <strong>Automatic (OS setting)</strong>: Switches tablet mode according to the OS settings. This setting is normally suitable.
- **Always enabled**: Always uses tablet mode for display and operation.
- **Always disabled**: Always uses normal mode for display and operation.

### User information

If you set your name, preferred form of address, birthday, and gender, ghosts that support this information might have something nice in store for you.

This information is used only to notify ghosts as user information and to process scripts.

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" button at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" button at the top right of the dialog does the same.
