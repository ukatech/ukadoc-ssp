# Preferences: Ghost (1)

This page explains the Ghost (1) page of the dialog opened by selecting Preferences in the Options submenu of the right-click menu.

This page contains settings related to ghosts.

These settings apply to all ghosts.

## Settings

- **Start one randomly selected ghost (discard the state from the previous session)**<br>
  Starts one randomly selected ghost at startup.<br>
  Use this together with automatic ghost switching to always have a randomly selected ghost running.
- **Select a ghost at startup**<br>
  Displays the ghost selection dialog at startup.
- **Do not use ghost-defined menus (enable on slower machines)**<br>
  When checked, the right-click menu uses the default item names and visibility, ignoring the ghost's specifications.<br>
  Normally, the right-click menu displays text specified by the ghost, but retrieving it can take considerable time and make the menu slow to appear.<br>
  Enable this setting in such cases to make the menu appear faster.<br>
  You may also want to check it if you find the menu difficult to read.
- **Do not talk when minimized**<br>
  Prevents ghosts from talking when they are minimized.<br>
  Some ghosts talk just before being minimized; this disables that behavior.
- **Do not detect when off-screen**<br>
  Disables detection of whether a ghost extends beyond the screen.<br>
  Some ghosts perform their own detection, in which case this setting is ignored.<br>
  In such cases, check the individual ghost's settings as well.
- **Do not detect character overlap**<br>
  Disables detection of whether characters are positioned on top of each other.<br>
  Some ghosts perform their own detection for this as well, so check the ghost's settings too.
- **Use a substitute key for middle-click**<br>
  This substitutes for pressing the middle button on a 3-button mouse or pressing the wheel on a mouse with a wheel. Hold the key specified here while left-clicking to produce the equivalent of a middle-click.<br>
  This setting is unnecessary if your mouse has a middle-button function.
- **Notify ghosts of music playback information**<br>
  Notifies ghosts of the track currently playing in supported music software, such as the standard Windows media player app. Supported ghosts can speak or display the name of the currently playing track and other information.
- **Place ghosts behind other windows at startup \[2.9.41 and later\]**<br>
  Places ghosts started with SSP behind other application windows. When SSP is launched at Windows startup, ghosts may appear in front of windows you are working in. Use this setting to avoid that.<br>
  If multiple ghosts are started, all of them are placed behind other windows.<br>
  Even if 「[Bring to front when talking](ghost2.md#喋る時に手前に出て来る)」 is enabled, ghosts will not come to the front the first time they talk after startup. From the second time onward, they will come to the front according to that setting.<br>
  Changes take effect the next time SSP starts. You can also use the startup option [`--boot-background`](../functions/option.md) to specify this behavior regardless of the setting.<br>
  This does not apply to ghosts that are always displayed on top. It also does not apply when ghosts are reloaded, switched, or called up.<br>
  In [Window mode](../functions/windowmode.md), the window containing the ghost is placed behind other windows (the ghost's own window in “Each ghost” mode, or the window shared by all ghosts in “Shared” mode).

### Network update

These settings control ghost network updates. You normally do not need to change them.

- **Enable automatic updates at startup**<br>
  Checks for updates automatically a short time after a ghost starts, at the specified interval in days.<br>
  If an update is available, it proceeds in the same way as an update started from the menu.
- **Update interval (days)**<br>
  Sets the interval between automatic updates in days.
- **Enable repair mode switch key**<br>
  If you hold the key set here while running a network update, SSP checks all ghost files and repairs the ghost by updating files that are damaged or not the latest version for any reason.<br>
  You can also use repair mode at all times by changing “Update check method” below.
- **Also check for balloon and shell updates when updating**<br>
  When updating a ghost, also updates the balloon and shell currently in use by the ghost, provided they support network updates.<br>
  It may appear that the update runs 2 or more times, but this is normal.
- **Update check method**<br>
  Specifies how to check for updated files.<br>
  The default “Strict” setting should work in most cases, but try changing it to “Standard” if updates always appear to be available or save files are overwritten.

### Automatic ghost switching

- **Enable automatic switching**

  Automatically switches ghosts at a specified interval.<br>
  “Random” searches for a random ghost to switch to at each interval, while “In order” switches ghosts in the order shown in the menu.

  When multiple ghosts are running, one of the currently running ghosts that can be switched (not minimized or otherwise inactive, and not excluded from automatic switching in [Folder settings](folder.md)) is randomly selected for switching at each interval.

### Ghost cache control

- **Enable ghost cache**<br>
  Enables the ghost cache feature.<br>
  When many ghosts are running and some are closed, the ghost cache keeps their information in memory so they can start faster if opened again.<br>
  Here you can set how many ghosts to cache and for how long.<br>
  If you have configured temporary ghost startup in [Connection (2)→SSTP](conn2.md) in Preferences, you may want to set a higher limit.<br>
  “Maximum number” sets the maximum number of ghosts to keep in the cache, and “Retention time” sets how long to keep them before releasing them from the cache.
- **Enable ghost and balloon list cache**<br>
  Keeps information about currently installed ghosts and balloons in memory at startup, reducing the time needed to list them.<br>
  This is useful if you have a large number installed.

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page of the Preferences dialog (in this case, this page).<br>
  The “?” in the upper-right corner of the dialog does the same thing.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” in the upper-right corner of the dialog does the same thing.
