# Preferences: Ghost (1)

This page explains the Ghost (1) page of the dialog opened by selecting Preferences from the Settings submenu of the right-click menu.

On this page, you can configure ghost-related settings.

These settings apply to all ghosts.

## Settings

- **Start one randomly selected ghost (discard the state from the previous session)**<br>
  Starts one randomly selected ghost at startup.<br>
  Used together with automatic ghost switching, this lets you keep a randomly selected ghost running at all times.
- **Select a ghost at startup**<br>
  Displays a ghost selection dialog at startup.
- **Do not use ghost-defined menus (enable on less powerful machines)**<br>
  When checked, the right-click menu ignores the ghost's specifications for item names and visibility and displays the default menu instead.<br>
  Normally, the right-click menu displays text specified by the ghost, but retrieving it can take considerable time and may delay the menu's appearance.<br>
  Enabling this setting in such cases makes the menu appear faster.<br>
  You may also want to check it if you find the menu difficult to read.
- **Do not talk when minimizing**<br>
  Prevents the ghost from talking when it is minimized.<br>
  Some ghosts talk just before being minimized; this disables that behavior.
- **Do not detect when characters are off-screen**<br>
  Disables detection of whether characters extend beyond the screen.<br>
  Some ghosts perform their own detection, in which case this setting is ignored.<br>
  In such cases, check the ghost's own settings as well.
- **Do not detect character overlap**<br>
  Disables detection of whether characters are positioned so that they overlap.<br>
  Some ghosts perform their own detection for this as well, so check the ghost's settings too.
- **Use a middle-click substitute key**<br>
  This substitutes for the middle button on a 3-button mouse or a press of the wheel on a mouse with a wheel button. Left-click while holding the key specified here to trigger the equivalent of a middle-click.<br>
  You do not need to configure this if your mouse has a middle-click function.
- **Notify ghosts of music playback information**<br>
  Sends information about the currently playing track to ghosts when using supported music software, such as the standard Windows media player app. Supported ghosts can talk about or display the name of the current track and other information.
- **Show ghosts behind other windows at startup \[2.9.41 and later\]**<br>
  Shows ghosts started when SSP launches behind other application windows. When SSP starts automatically immediately after Windows starts, ghosts may appear in front of windows you are working in. Use this setting to avoid that.<br>
  If multiple ghosts start, they all appear behind other windows.<br>
  Even if "[Bring to front when talking](ghost2.md#喋る時に手前に出て来る)" is enabled, ghosts will not come to the front for their first talk after startup. From the second talk onward, they come to the front according to that setting.<br>
  Changes take effect the next time SSP starts. You can also use the startup option [`--boot-background`](../functions/option.md) regardless of this setting.<br>
  This does not apply to ghosts set to always appear on top or to startup in [Window mode](../functions/windowmode.md). It also does not apply when a ghost is reloaded, switched, or called.
  
### Network update

These settings control network updates for ghosts. Normally, you do not need to change them.

- **Enable automatic updates at startup**<br>
  Automatically checks for updates a short time after the ghost starts, at the specified interval in days.<br>
  If an update is available, it proceeds in the same way as an update started from the menu.
- **Update interval (days)**<br>
  Sets the automatic update interval in days.
- **Enable the key for switching to repair mode**<br>
  If you run a network update while holding the key set here, SSP checks all of the ghost's files and repairs the ghost by updating files that are damaged or otherwise not up to date.<br>
  You can also make repair mode the default under "Update check method" below.
- **Also check for balloon and shell updates when updating**<br>
  When updating a ghost, also updates the balloon and shell it is currently using, provided they support network updates.<br>
  This may look as though updates are being performed 2 or more times, but that is normal.
- **Update check method**<br>
  Specifies how updated files are checked.<br>
  Normally, leaving this set to "Strict" should cause few problems, but if you experience issues such as updates always being available or save files being overwritten, try changing it to "Standard".

### Automatic ghost switching

- **Enable automatic switching**

  You can automatically switch ghosts at regular intervals.<br>
  With "Random", a ghost to switch to is chosen at random at each interval. With "Sequential", ghosts are switched in the order shown in the menu.

  When multiple ghosts are running, one of the currently running ghosts eligible for switching is randomly selected and switched at each interval. Eligible ghosts are those that are not unable to operate, such as minimized ghosts, and for which automatic switching has not been disabled in [Folder settings](folder.md).

### Ghost cache control

- **Enable ghost cache**<br>
  Enables the ghost cache feature.<br>
  When many ghosts are running and some are closed, the ghost cache retains their information in memory so they can be started more quickly the next time.<br>
  Here you can set how many ghosts to keep in the cache and for how long.<br>
  If you have configured temporary ghost startup under [Connection (2)→SSTP](conn2.md) in Preferences, consider setting a higher limit.<br>
  Set the maximum number of ghosts to retain in the cache with "Maximum count" and the time before they are released from the cache with "Retention time".
- **Enable ghost and balloon list cache**<br>
  Retains information about installed ghosts and balloons in memory at startup, reducing the time needed to list them.<br>
  This is useful if you have a large number installed.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark at the top right of the dialog does the same.
