# Preferences: Ghost (2)

This page explains the Ghost (2) page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

This page contains default settings for individual ghosts.

These settings are the defaults for [Ghost preferences](eachghost.md).

## Settings

- **Disable sound**<br>
  Disables all sound controlled through SSP, preventing it from playing any sounds.<br>
  This does not affect sounds that a ghost plays on its own without using SSP.
- **Always on top**<br>
  Always displays the ghost in front of other windows on the desktop, whether it is talking or not.
- **Ignore SERIKO Move (ON for slower machines) \[Per shell\]**<br>
  Forcibly disables features that keep the ghost moving continuously, such as floating effects.<br>
  Enable this to reduce the load if window movement is putting a significant strain on your machine.
- **Enable balloon position adjustment**<br>
  Controls whether you can adjust the balloon position by **dragging** it.<br>
  Disable this if you do not want to adjust its position.
  
### Development options

!!! tip "ヒント"

    This section is displayed only when [development options are enabled](ippan.md).

- **Ignore undefined surfaces \[Per shell\]**<br>
  Ignores miscellaneous image files, such as those for animations, that are not defined as character expressions. It is normally safe to leave this OFF.<br>
  Enabling this can cause problems, especially with older ghosts.
- **Show elements marked as hidden**<br>
  Displays all elements configured not to be shown in a form users can interact with, such as those hidden to prevent spoilers or reserved for internal use.<br>
  In some cases, you must reload the ghost for this to take effect.<br>
  We recommend using this only for debugging.

### Shell scaling \[Per shell\]

These settings control the character's display scale.

- **Scale balloon together**<br>
  Scales the balloon by the same factor.
- **Interpolation when scaling (slow)**<br>
  Controls whether interpolation is used to improve the appearance of scaled images.<br>
  When ON, scaling is relatively slow but looks smoother.
- **Balloon interpolation (slightly slow)**<br>
  Controls whether interpolation is used to improve the appearance of balloons when scaled.<br>
  When ON, scaling is relatively slow, but turning it OFF may make text difficult to read.
- **Common shell scale settings...**<br>
  Sets the scaling factor for all characters. The value set here becomes the default, and you can also configure each character individually.
- **Common balloon scale settings...**<br>
  Sets the scaling factor for all balloons. The value set here becomes the default, and you can also configure each balloon individually.

### Free character movement \[Per shell\]

Controls whether characters can be moved freely by **dragging** them.

- **Always allow free movement**<br>
  Always allows free movement.
- **Ghost setting**<br>
  Uses the ghost's setting.
- **Always restrict**<br>
  Keeps the character attached to the bottom of the screen.

### Bring to front when talking

Controls whether a ghost behind other windows comes to the front when it talks.

- **Bring to front**<br>
  Brings the ghost to the front.
- **Except during updates**<br>
  Brings the ghost to the front, except when it talks during an update.
- **Do not bring to front**<br>
  Does not bring the ghost to the front (more precisely, it does not make the ghost come to the front).
- **Send to back when finished talking**<br>
  When checked, sends the ghost behind other windows after it finishes talking.

In [Window mode](../functions/windowmode.md), it is the window containing the ghost that moves to the front or back. When set to "Each ghost", that ghost's window moves. When set to "Shared", the window is shared by all ghosts, so these settings have no effect (the same applies to the Sakura Script `\v`).

### Reset all ghost settings to defaults

Resets all [individual ghost settings](eachghost.md) to the current settings in Preferences.

<strong>\[Per shell\] = Per-shell setting</strong>

## Buttons at the bottom

- **Help**<br>
  Opens the help page for the current page of the Preferences dialog (that is, this page).<br>
  The "?" button at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" button at the top right of the dialog does the same.
