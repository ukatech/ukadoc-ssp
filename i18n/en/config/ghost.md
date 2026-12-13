# Settings: Ghost (1)

This page explains the “Ghost (1)” page of the dialog opened by selecting “Preferences” from the “Options” submenu of the right-click menu.

This page contains settings related to ghosts.

These settings apply to all ghosts.

## Settings

- **Start one randomly selected ghost (discard the state from the previous session)**<br>
  Starts one randomly selected ghost at startup.<br>
  Use this with automatic ghost switching to keep a randomly selected ghost running at all times.
- **Select a ghost at startup**<br>
  Displays a ghost selection dialog at startup.
- **Do not use ghost-defined menus (enable on slower machines)**<br>
  When checked, the right-click menu uses the default item names and visibility settings, ignoring those specified by the ghost.<br>
  Normally, the right-click menu displays text specified by the ghost, but retrieving it can take time and may slow down the menu.<br>
  Enabling this setting in such cases makes the menu appear faster.<br>
  You may also want to check it if you find the menu hard to read.
- **Do not talk when minimized**<br>
  Prevents ghosts from talking when minimized.<br>
  Some ghosts talk just before they are minimized; this disables that behavior.
- **Do not detect when off-screen**<br>
  Disables detection of whether a ghost extends beyond the screen.<br>
  Some ghosts perform their own detection and ignore this setting.<br>
  In that case, check the individual ghost's settings as well.
- **Do not detect character overlap**<br>
  Disables detection of whether characters are positioned on top of each other.<br>
  Some ghosts perform their own detection, so check the ghost's settings as well.
- **Use a substitute key for middle-click**<br>
  This substitutes for the middle button on a 3-button mouse or pressing the wheel on a mouse with a wheel. Hold the specified key while left-clicking to produce a middle-click response.<br>
  You do not need this setting if your mouse has a middle-click function.<br>
  You can select the key only when this option is checked. It is disabled by default, and the default key is Shift.
- **Notify ghosts of music playback information**<br>
  Sends information about the current track to ghosts when using supported music playback software, such as the standard Windows media player app. Supported ghosts can speak or display the current track name and other information.
- **Place ghosts behind other windows at startup \[2.9.41 and later\]**<br>
  Places ghosts started with SSP behind other application windows. When SSP starts automatically immediately after Windows starts, ghosts may appear in front of windows you are working in. Use this option to avoid that.<br>
  If multiple ghosts start, all of them are placed behind other windows.<br>
  Even if “[Bring to front when speaking](ghost2.md#喋る時に手前に出て来る)” is enabled, ghosts will not come to the front for their first speech after startup. From the second time onward, they will come to the front according to that setting.<br>
  Changes take effect the next time SSP starts. You can also use the startup option [`--boot-background`](../functions/option.md) to specify this behavior regardless of the setting.<br>
  Ghosts set to always appear on top are excluded. This also does not apply when reloading, switching, or calling a ghost.<br>
  In [Window mode](../functions/windowmode.md), the window containing the ghost is placed behind other windows (the ghost's own window for “Individual ghost,” or the window shared by all ghosts for “Shared”).

### Network update

These settings control ghost network updates. Normally, you do not need to change them.

- **Enable automatic updates at startup**<br>
  Automatically checks for updates a short time after a ghost starts, at the configured interval in days.<br>
  Only if an update is available, it performs the same action as running an update from the menu. Disabled by default.
- **Update interval (days)**<br>
  Sets the interval between automatic updates in days. The minimum is 1 day, and the default is 7 days. You can enter a value only when “Enable automatic updates at startup” is checked.
- **Enable repair mode modifier key**<br>
  If you hold the key configured here while performing a network update, SSP checks all ghost files and repairs the ghost by updating files that are damaged or not the latest version for any reason.<br>
  Disabled by default, with Shift as the default key. You can select the key only when this option is checked.<br>
  You can also make repair mode the default under “Update check method” below.
- **Also check for balloon and shell updates when updating**<br>
  When updating a ghost, also updates the balloon and shell currently in use by the ghost, but only if they support network updates.<br>
  It may look as though the update runs 2 or more times, but this is normal.
- **Update check method**<br>
  Select one of the following 3 methods for checking updated files.
  - Standard (compatible with other implementations)
  - Strict (SSP default)
  - Repair mode (check all files)

  In most cases, leaving this set to “Strict” should work fine. If you encounter issues such as updates always being detected or save files being overwritten, try changing it to “Standard.”

### Automatic ghost switching

- **Enable automatic switching**

  Automatically switches ghosts at a set interval. Disabled by default.<br>
  “Random” searches for a randomly selected ghost at each interval, while “In order” switches ghosts in the order shown in the menu.<br>
  The minimum “Switching interval (minutes)” is 1 minute, and the default is 10 minutes. You can select the interval and “Random” or “In order” only when “Enable automatic switching” is checked.

  When multiple ghosts are running, one eligible ghost is randomly selected and switched at each interval. Eligible ghosts must be able to operate (not minimized or otherwise inactive) and must not have automatic switching disabled in [Folder settings](folder.md).

### Ghost cache control

- **Enable ghost cache**<br>
  Enables the ghost cache feature.<br>
  When multiple ghosts are running, this feature keeps information about closed ghosts in memory so they can start faster if opened again.<br>
  Here you can set how many ghosts to cache and for how long. Disabled by default.<br>
  If you have configured temporary ghost startup under [Connection (2)→SSTP](conn2.md) in Preferences, consider setting a higher limit.<br>
  “Maximum retained” sets the maximum number of ghosts in the cache, and “Retention time (minutes)” sets how long they remain before being released. The minimum maximum count is 1, with a default of 5; the minimum retention time is 3 minutes, with a default of 5 minutes. You can enter values only when “Enable ghost cache” is checked.
- **Enable ghost and balloon list cache**<br>
  Keeps information about currently installed ghosts and balloons in memory at startup, reducing the time needed to enumerate them.<br>
  This is useful when you have a large number installed. Enabled by default.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark in the upper-right corner of the dialog does the same.
