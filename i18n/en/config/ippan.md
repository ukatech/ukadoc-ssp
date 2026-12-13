# Preferences: General

This page describes the General page of the dialog opened by selecting Preferences in the Options submenu of the right-click menu.

On this page, you can configure settings for SSP as a whole.

## Settings

- **Automatically check for SSP updates**<br>
  Automatically checks for SSP updates. This checkbox has three states.

  - When checked, updates are downloaded automatically and installed automatically the next time SSP starts.
  - When gray (showing a horizontal bar), SSP asks whether to install an available update.
  - When unchecked, SSP does not check automatically.

  SSP checks every 24 hours, starting when the ghost is able to talk. This setting also applies to update checks for SSP language packs.

- **Associate files with SSP**<br>
  Associates files such as NARs (Nanika ARchives, packages for ghosts, shells, and other content) with SSP, allowing you to install them by double-clicking them while SSP is running.<br>
  There should normally be no problem leaving this ON, but turn it OFF if you also use another “Nanika” runtime or do not want the registry modified. It is ON by default when SSP is installed using the installer, and OFF by default when you set up the ZIP version or similar yourself.

  This checkbox has three states.

  - When checked, SSP associates files and registers an SSP shortcut in the Start menu, as well as the SSP name and icon shown in Windows notifications.
  - When gray (showing a horizontal bar), SSP does not associate files and removes any existing associations, but registers the Start menu shortcut and notification name and icon.
  - When unchecked, SSP registers none of these and removes any existing registrations.
- **Always show the uninstall menu**<br>
  The menu is normally controlled by the ghost's settings, but turning this ON always displays the button for uninstalling the ghost.
- **Always show the task tray icon**<br>
  When unchecked, the task tray icon is shown only when the ghost is minimized.<br>
  It is generally best to leave this ON unless there is a problem, such as a shortage of system resources.
- **Show README after installation**<br>
  Displays the ghost's documentation when installation is complete.
- **Register hotkeys**<br>
  Controls whether to register always-active hotkeys beginning with Ctrl-Shift. The registered hotkeys are **Ctrl+Shift+Enter** to minimize the ghost and **Ctrl+Shift+Delete** to close the balloon.<br>
  Disable this if the hotkeys conflict with other software.
- **Show transparent status window**<br>
  Displays a MATERIA (Ukagaka)-style status window at startup.<br>
  This feature originated as a 2015 April Fools' joke.
- **Perform virus checks \[Win10 or later\]**<br>
  Checks for viruses before placing new data during a network update or installation. If a problem is detected, the installation or update immediately fails with an error.<br>
  This feature is available only on Windows 10 or later. On unsupported systems, this checkbox is grayed out and cannot be changed.
- **Enable developer features \[Use with caution!\]**<br>
  Enables features for ghost developers, such as removing certain locks and displaying errors.<br>
  Misusing these features can cause ghost malfunctions or reveal internal information, potentially resulting in major spoilers.<br>
  Normally, leave this OFF.

  When you first turn this ON, a confirmation warns you to be prepared for major ghost spoilers and similar issues. Select “Yes” to turn it ON and apply the following recommended settings for developers at the same time.

  - Turn ON “Create update files or NARs when a folder is dropped”
  - Turn ON “Hide when a surface does not exist”
  - Turn ON “Use a version control tool for updates when available”
  - Set “Notify when errors of this level or higher occur” to “3.Warning”
  - Turn OFF “Use exception handler”

  These settings are on the “[Development/Other](dev.md)” page in Preferences.

  When ON, “Development/Other” appears in the Preferences page list. When turned OFF, “Development/Other” disappears from the list.

### Dark mode

Displays dialogs in dark mode (a dark color theme). Restart SSP for changes to take effect. This cannot be selected if the OS does not support dark mode.

- <strong>Automatic (OS setting)</strong>: Switches dark mode according to the OS setting. This setting is usually suitable.
- **Always dark**: Always displays and operates in dark mode.
- **Always light**: Always displays and operates in normal mode.

### Sensor/location access

Controls whether SSP may use information from sensors in your PC (primarily light sensors and accelerometers in laptops and tablets) and location information (GPS, WiFi triangulation, etc.).<br>
SSP itself does not leak this information by sending it outside the application or otherwise.

- <strong>Enabled (OS setting)</strong>: Uses all sensor and location information according to the OS settings.
- **Exclude location**: Uses sensor information only, not location information.
- **Disable all**: Does not use any sensor or location information.

### Tablet mode switching

When tablet mode is active, the right-click menu items are spaced farther apart and other behavior is adapted for tablets.

- <strong>Automatic (OS setting)</strong>: Switches tablet mode according to the OS setting. This setting is usually suitable.
- **Always enabled**: Always displays and operates in tablet mode.
- **Always disabled**: Always displays and operates in normal mode.

### User information

If you set your name, preferred form of address, birthday, and gender, ghosts that support this information might have something nice in store for you.

This information is used only to provide user information to ghosts and process scripts.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark at the top right of the dialog does the same.
