# Preferences: Ghost (2)

This page explains the Ghost (2) page of the dialog opened by selecting Preferences from the Settings submenu of the right-click menu.

This page lets you configure the default settings for individual ghosts.

These settings serve as the defaults for [Ghost preferences](eachghost.md).

## Settings

- **Mute sounds**<br>
  Disables all sound functions controlled through SSP so that no sounds are played.<br>
  This does not affect sounds played by a ghost itself, without relying on SSP.
- **Always on top**<br>
  Always displays the ghost in front of other windows on the desktop, whether or not it is talking.
- **Ignore SERIKO Move (turn on for low-powered machines) \[Per-shell\]**<br>
  Forces off features that keep the ghost moving continuously, such as floating effects.<br>
  Enabling this can reduce the load if window movement is placing a considerable strain on the system.
- **Enable balloon position adjustment**<br>
  Sets whether you can adjust the balloon's position by **dragging** it.<br>
  Disable this if you do not want to use position adjustment.

### Development options

!!! tip "ヒント"

    This section is displayed only when [development options are enabled](ippan.md).

- **Ignore undefined surfaces \[Per-shell\]**<br>
  Ignores miscellaneous image files, such as those used for animation, that are not defined as character expressions. Normally, leaving this OFF is fine.<br>
  Turning this ON can cause problems, especially with older ghosts.
- **Show elements marked as hidden**<br>
  Shows all elements set not to be displayed for user interaction, such as those hidden to prevent spoilers or intended for internal use.<br>
  You may need to reload the ghost for this to take effect.<br>
  This is recommended for debugging only.

### Shell scale \[Per-shell\]

These settings relate to the character's display scale.

- **Scale balloon together**<br>
  Scales the balloon by the same factor as the shell.
- **Interpolation when scaling (slow)**<br>
  Sets whether to use interpolation to improve the appearance when scaling.<br>
  When ON, scaling is relatively slow but looks smoother.
- **Balloon interpolation (somewhat slow)**<br>
  Sets whether to use interpolation to improve the balloon's appearance when scaling.<br>
  When ON, scaling is relatively slow, but turning it OFF may make text difficult to read.
- **Common shell scale settings...**<br>
  Sets the scale for all characters. The value set here becomes the default, and you can also configure each character individually.
- **Common balloon scale settings...**<br>
  Sets the scale for all balloons. The value set here becomes the default, and you can also configure each balloon individually.

### Free character movement \[Per-shell\]

Sets whether the character can be moved freely by **dragging** it.

- **Always allow free movement**<br>
  Allows free movement at all times.
- **Ghost setting**<br>
  Uses the ghost's own setting.
- **Always restrict**<br>
  Keeps the character snapped to the bottom of the screen.

### Bring to front when talking

Sets whether the ghost comes to the front when it talks while behind other windows.

- **Come to front**<br>
  Brings the ghost to the front.
- **Except during updates**<br>
  Brings the ghost to the front, except when it talks during an update.
- **Do not come to front**<br>
  Does not bring the ghost to the front (more precisely, it does not force it to come to the front).
- **Send behind when finished talking**<br>
  When checked, sends the ghost behind other windows after it finishes talking.

In [Window mode](../functions/windowmode.md), it is the window containing the ghost that comes to the front or moves behind other windows. With "Per ghost", that ghost's window moves. With "Shared", the window is shared by all ghosts, so these settings have no effect (the same applies to `\v` in Sakura Script).

### Reset settings for all ghosts

Resets all [individual ghost settings](eachghost.md) to the current values in Preferences.

<strong>\[Per-shell\] = Per-shell setting</strong>

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark in the upper-right corner of the dialog does the same.
