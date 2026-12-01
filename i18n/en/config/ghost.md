# Preferences: Ghost (1)

This page explains the Ghost (1) page of the dialog opened by selecting Preferences in the Settings submenu of the right-click menu.

This page contains settings related to ghosts.

These settings apply to all ghosts.

## Settings

- **Start one randomly selected ghost (discard the state from the previous session)**<br>
  Starts one randomly selected ghost at startup.<br>
  Use this together with automatic ghost switching to always have a randomly selected ghost running.
- **Select a ghost at startup**<br>
  Displays a ghost selection dialog at startup.
- **Do not use ghost-defined menus (enable on less powerful machines)**<br>
  When checked, the right-click menu uses the default item names and visibility, ignoring the ghost's specifications.<br>
  Normally, the right-click menu displays text specified by the ghost, but retrieving it can take some time and slow down the menu.<br>
  Enable this setting in such cases to make the menu appear faster.<br>
  You may also want to enable it if you find the menu difficult to read.
- **Do not speak when minimized**<br>
  Prevents the ghost from speaking when it is minimized.<br>
  Some ghosts speak just before being minimized; this disables that behavior.
- **Do not detect when off-screen**<br>
  Disables detection of whether the ghost extends beyond the screen.<br>
  Some ghosts perform their own detection, in which case this setting is ignored.<br>
  If so, check the individual ghost's settings as well.
- **Do not detect character overlap**<br>
  Disables detection of whether characters are positioned so that they overlap.<br>
  Some ghosts perform their own detection for this as well, so check the ghost's settings too.
- **Use a middle-click substitute key**<br>
  This substitutes for pressing the middle button on a 3-button mouse or pressing the wheel on a mouse with a wheel. Hold the key specified here while left-clicking to trigger the equivalent of a middle-click.<br>
  This setting is unnecessary if your mouse has a middle-click function.
- **Notify ghosts of music playback information**<br>
  Notifies ghosts of the track currently playing in supported music players, such as the standard Windows media player app. Supported ghosts can speak or display the name of the current track and other information.
- **Show ghosts behind other windows at startup \[2.9.41 or later\]**<br>
  Places ghosts started with SSP behind other application windows. When SSP starts automatically just after Windows starts, ghosts may appear in front of windows you are working in. Use this setting to avoid that.<br>
  If multiple ghosts are started, all of them are placed behind other windows.<br>
  Even if "[Bring to front when speaking](ghost2.md#喋る時に手前に出て来る)" is enabled, ghosts will not come to the front for their first utterance after startup. From the second utterance onward, they will come to the front according to that setting.<br>
  Changes take effect the next time SSP starts. You can also use the startup option [`--boot-background`](../functions/option.md) to enable this regardless of the setting.<br>
  This does not apply to ghosts set to always appear in front. It also does not apply when ghosts are reloaded, switched, or called up.<br>
  In [Window mode](../functions/windowmode.md), the window containing the ghost is placed behind other windows (the ghost's own window for "Individual ghost", or the window shared by all ghosts for "Shared").

### Network update

These settings control network updates for ghosts. Normally, you do not need to change them.

- **Enable automatic updates at startup**<br>
  Checks for updates automatically shortly after a ghost starts, at the specified interval in days.<br>
  If an update is available, it is applied in the same way as an update run from the menu.
- **Update interval (days)**<br>
  Sets the interval between automatic updates in days.
- **Enable the key for switching to repair mode**<br>
  If you hold the key specified here during a network update, SSP checks all of the ghost's files and repairs the ghost by updating any files that are damaged or not up to date for any reason.<br>
  You can also set repair mode to be used always under "Update check method", described below.
- **Also check for balloon and shell updates when updating**<br>
  When updating a ghost, also runs network updates for the balloon and shell currently in use by the ghost, provided they support network updates.<br>
  It may appear that updates are performed 2 or more times, but this is normal.
- **Update check method**<br>
  Specifies how to check for updated files.<br>
  Normally, leaving this set to "Strict" should work in most cases, but if you encounter problems such as updates always being available or save files being overwritten, try changing it to "Standard".

### Automatic ghost switching

- **Enable automatic switching**

  Automatically switches ghosts at a set interval.<br>
  "Random" searches for a random ghost to switch to at each interval, while "Sequential" switches ghosts in the order shown in the menu.

  When multiple ghosts are running, one of the currently running ghosts eligible for switching is randomly selected and switched at each interval. Eligible ghosts must not be in an inactive state, such as minimized, and must not have automatic switching disabled in [Folder settings](folder.md).

### Ghost cache control

- **Enable ghost cache**<br>
  Enables the ghost cache function.<br>
  When many ghosts are running and some are closed, the ghost cache keeps their information in memory so they can start faster if opened again.<br>
  Here you can set how many ghosts to cache and for how long.<br>
  If you have configured temporary ghost startup under [Connection (2)→SSTP](conn2.md) in Preferences, you may want to set a higher value.<br>
  "Maximum number" sets the maximum number of ghosts kept in the cache, and "Retention time" sets how long they remain there before being released.
- **Enable ghost and balloon list cache**<br>
  Keeps information about currently installed ghosts and balloons in memory at startup, reducing the time needed to list them.<br>
  This is useful if you have many installed.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (this page).<br>
  The "?" in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" in the upper-right corner of the dialog does the same.
