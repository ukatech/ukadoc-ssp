# Options: General

This page explains the General page of the dialog opened by selecting Preferences in the Options submenu of the right-click menu.

Use this page to configure settings for SSP as a whole.

## Settings

- **Automatically check for SSP updates**<br>
  Automatically checks for SSP updates. When the checkbox is gray or shows a horizontal bar, SSP asks whether to install available updates. When checked, SSP downloads updates automatically and installs them the next time it starts.
- **Associate files with SSP**<br>
  Associates files such as NAR (Nanika ARchive, a package file for ghosts, shells, and more) with SSP, so you can install them by double-clicking them while SSP is running.<br>
  This is generally safe to enable, but disable it if you also use another Nanika implementation or do not want the registry modified. It is disabled by default.
- **Always show the uninstall menu**<br>
  The menu is normally controlled by the ghost, but enabling this always displays the button for uninstalling the ghost.
- **Always show the system tray icon**<br>
  When unchecked, the system tray icon appears only when the ghost is minimized.<br>
  It is generally best to keep this enabled unless you have a problem such as limited system resources.
- **Show README on installation**<br>
  Displays the ghost's instructions when installation is complete.
- **Register hotkeys**<br>
  Determines whether to register always-active hotkeys starting with Ctrl-Shift.<br>
  Disable this if they conflict with other software.
- **Show transparent status window**<br>
  Displays a MATERIA (Ukagaka)-style status window at startup.<br>
  This feature was originally an April Fools' joke in 2015.
- **Perform virus checks \[Windows 10 or later\]**<br>
  Checks for viruses before placing new data during a network update or installation. If a problem is found, the installation or update fails immediately.<br>
  This feature is available only on Windows 10 or later.
- **Enable developer features \[Use with caution!\]**<br>
  Enables features for ghost developers, such as removing certain locks and displaying errors.<br>
  Using these features inappropriately may cause ghosts to malfunction or reveal internal information, resulting in major spoilers.<br>
  Normally, leave this disabled.

### Dark mode

Displays dialogs in dark mode (a dark-colored theme).

- <strong>Automatic (OS setting)</strong>: Switches dark mode according to the OS settings. This setting is normally suitable.
- **Always dark**: Always displays and operates in dark mode.
- **Always light**: Always displays and operates in normal mode.

### Sensor and location data

Determines whether SSP may use data from PC sensors (mainly light sensors and accelerometers in laptops and tablets) and location data (such as GPS or WiFi triangulation).<br>
SSP itself does not leak this information by sending it to external parties.

- <strong>Enabled (OS setting)</strong>: Uses all sensor and location data according to the OS settings.
- **Except location data**: Uses sensor data only, excluding location data.
- **Disable all**: Does not use any sensor or location data.

### Tablet mode

When tablet mode is enabled, the right-click menu items are spaced farther apart and other behavior is adapted for tablets.

- <strong>Automatic (OS setting)</strong>: Switches tablet mode according to the OS settings. This setting is normally suitable.
- **Always enabled**: Always displays and operates in tablet mode.
- **Always disabled**: Always displays and operates in normal mode.

### User information

If you set your name, preferred form of address, birthday, and gender, something nice might happen with ghosts that support this information.

This information is used only to provide user information to ghosts and process scripts.

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” in the upper-right corner of the dialog does the same.
