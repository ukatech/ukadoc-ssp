# Preferences: Ghost (2)

This page explains the Ghost (2) page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

This page provides default settings for individual ghosts.

These settings serve as the defaults for [Ghost preferences](eachghost.md).

## Settings

- **Disable sound**<br>
  Disables all sound functions controlled by SSP, preventing them from playing any sound.<br>
  This does not affect sounds played by ghosts themselves without using SSP.
- **Always on top**<br>
  Always displays the ghost in front of all other desktop windows, whether or not it is talking.
- **Ignore SERIKO Move (enable on slower machines) \[Per shell\]**<br>
  Forces off features that keep the ghost moving continuously, such as floating effects.<br>
  Enabling this can reduce the load if window movement is putting a significant strain on your system.
- **Enable balloon position adjustment**<br>
  Controls whether you can adjust the balloon's position by **dragging** it.<br>
  Disable this if you do not want to use position adjustment.
  
### Developer options

!!! tip "ヒント"

    This section is displayed only when [developer options are enabled](ippan.md).

- **Ignore undefined surfaces \[Per shell\]**<br>
  Ignores miscellaneous image files, such as those used for animations, that are not defined as character expressions. Normally, leaving this off is fine.<br>
  Enabling this can cause problems, especially with older ghosts.
- **Show elements marked as hidden**<br>
  Displays all elements configured not to be shown in a user-accessible form, such as those hidden to prevent spoilers or intended for internal use.<br>
  You may need to reload the ghost for this setting to take effect.<br>
  Using this only for debugging is recommended.

### Shell scaling \[Per shell\]

These settings control the character's display scale.

- **Scale balloon together**<br>
  Scales the balloon by the same amount. When selected, the balloon follows the shell's scale, and "Common balloon scale settings..." becomes unavailable.
- **Interpolation when scaling (slow)**<br>
  Controls whether interpolation is used to improve appearance when scaling.<br>
  Enabling this makes scaling relatively slower, but improves its appearance.
- **Balloon interpolation (slightly slow)**<br>
  Controls whether interpolation is used to improve the balloon's appearance when scaling.<br>
  Enabling this makes scaling relatively slower, but disabling it may make text difficult to read.
- **Common shell scale settings...**<br>
  Sets the scale for all characters. The value set here becomes the default, and you can also configure each character individually.
- **Common balloon scale settings...**<br>
  Sets the scale for all balloons. The value set here becomes the default, and you can also configure each balloon individually.

### Free character movement \[Per shell\]

Controls whether you can **drag** the character to any position.

- **Always allow free movement**<br>
  Always allows free movement.
- **Ghost setting**<br>
  Uses the ghost's own setting.
- **Always restrict**<br>
  Keeps the character snapped to the bottom of the screen.

### Come to front when talking

Controls whether the ghost comes to the front when it starts talking while behind other windows.

- **Come to front**<br>
  Brings the ghost to the front.
- **Except during updates**<br>
  Brings the ghost to the front, except when it talks during an update.
- **Do not come to front**<br>
  Does not bring the ghost to the front (more precisely, it does not force it to the front).
- **Move behind other windows when finished talking**<br>
  When selected, the ghost moves behind other windows after it finishes talking. This is enabled by default. You cannot change this checkbox when "Do not come to front" is selected.

In [Window mode](../functions/windowmode.md), it is the window containing the ghost that moves to the front or behind other windows. With "Each ghost", that ghost's window moves. With "Shared", the window is shared by all ghosts, so these settings have no effect (the same applies to `\v` in Sakura Script).

### Reset settings for all ghosts to defaults

Press "Execute" to reset all [individual ghost settings](eachghost.md) to the current values in Preferences. Progress is shown in the progress bar to the right.

<strong>\[Per shell\] = Individual shell setting</strong>

## Buttons at the bottom

- **Apply(&A)**<br>
  Saves the current settings and applies them to all running ghosts. Changes are also saved and applied when you move to another page or close Preferences.
- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" button at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" button at the top right of the dialog does the same.
