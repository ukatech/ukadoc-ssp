# Preferences: Ghost preferences

!!! tip "ヒント"

    The default values for these settings are configured in [Ghost (2)](ghost2.md) in Preferences. Ghost preferences take precedence over Preferences.

## Settings

A partially checked checkbox (■) means the setting is not set and uses the default.

- **Mute sounds**<br>
  Stops all sounds controlled through SSP and prevents them from playing.<br>
  Note that some ghosts can play sounds on their own without using SSP; those sounds cannot be controlled by this setting.
- **Always on top**<br>
  Always displays the ghost in front of everything else on the desktop, whether or not it is talking.
- **Ignore SERIKO Move (turn ON for less powerful machines)**<br>
  Forces OFF features that keep the ghost moving continuously, such as floating effects.<br>
  Enable this to reduce the load if window movement is particularly resource-intensive.
- **Enable balloon position adjustment**<br>
  Sets whether you can adjust the balloon position by **dragging** it.<br>
  Disable this if you do not want to use position adjustment.

### Developer options

!!! tip "ヒント"

    This section is only displayed when [developer options are enabled](ippan.md).

- **Ignore undefined surfaces**<br>
  Ignores miscellaneous image files, such as those used for animation, that are not defined as ghost expressions. Normally, leaving this OFF is fine.<br>
  Turning it ON can cause problems, especially with older ghosts.
- **Show elements marked as hidden**<br>
  Shows all elements configured not to be displayed for user interaction, such as those hidden to prevent spoilers or intended for internal use.<br>
  You may need to reload the ghost for this to take effect.<br>
  We recommend using this only for debugging.

### Shell scaling

These settings relate to the character's display scale.

- **Scale balloon together**<br>
  Scales the balloon by the same factor as the character.
- **Interpolation when scaling (slow)**<br>
  Sets whether to use interpolation to improve the appearance of scaled images.<br>
  When ON, scaling is relatively slow but looks better.
- **Balloon interpolation (somewhat slow)**<br>
  Sets whether to use interpolation to improve the appearance of scaled balloons.<br>
  When ON, scaling is relatively slow, but turning it OFF may make text difficult to read.

### Free character movement

This setting determines whether you can **drag** the character to any position.

- **Always move freely**<br>
  Always allows free movement.
- **Ghost setting**<br>
  Uses the ghost's setting.
- **Always restrict**<br>
  Keeps the character attached to the bottom of the screen.

### Bring to front when talking

This setting determines whether the ghost comes to the front when it talks while behind other windows.

- **Bring to front**<br>
  Brings the ghost to the front.
- **Except during updates**<br>
  Brings the ghost to the front, except for talk during updates.
- **Do not bring to front**<br>
  Does not bring the ghost to the front (more precisely, it does not force it to the front).
- **Send to back after talking**<br>
  When checked, sends the ghost behind other windows after it finishes talking.

## Buttons at the bottom

- **Default settings**<br>
  Opens the [Ghost (2)](ghost2.md) page of the Preferences dialog.<br>
  The settings in Ghost (2) are the defaults for Ghost preferences and are used when a setting is not set.
- **Reset(&R)**<br>
  Resets all settings to their defaults.<br>
  You can configure the defaults in [Ghost (2)](ghost2.md) in Preferences.
- **Apply(&A)**<br>
  Saves the current settings.
- **OK**<br>
  Saves the current settings and closes the dialog.
