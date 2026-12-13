# Settings: Ghost preferences

!!! tip "ヒント"

    The defaults for the settings here are configured under [Ghost(2)](ghost2.md) in Preferences. Ghost preferences take precedence over Preferences.

## Settings

A checkbox in the half-checked state (■) means the setting is unset (that is, the default is used). For radio buttons, the setting is unset when none is selected.

Settings marked \[Per shell\] after their names are saved separately for each shell. Those without the mark are saved separately for each ghost.

- **Mute sound**<br>
  Stops all sounds controlled through SSP and prevents them from playing.<br>
  Note that some ghosts can play sounds themselves without relying on SSP, and those sounds cannot be controlled here.
- **Always on top**<br>
  Always displays the ghost in front of everything else on the desktop, whether or not it is talking.
- **Ignore SERIKO Move (turn ON for low-powered machines) \[Per shell\]**<br>
  Forces off features that keep the ghost moving continuously, such as floating effects.<br>
  Enabling this can reduce the load if window movement is placing a heavy burden on the machine.
- **Enable balloon position adjustment**<br>
  Determines whether you can adjust the balloon position by **dragging** it.<br>
  Disable this if you do not want to use position adjustment.
  
### Developer options

!!! tip "ヒント"

    This section appears only when [developer options are enabled](ippan.md).

- **Ignore undefined surfaces \[Per shell\]**<br>
  Ignores miscellaneous image files, such as those used for animation, that are not defined as ghost expressions. Leaving this OFF is normally fine.<br>
  Turning it ON may cause problems, especially with older ghosts.
- **Show hidden items**<br>
  Displays all items configured not to be shown in a user-accessible form, such as items hidden to prevent spoilers or intended for internal use.<br>
  You may need to reload the ghost for this to take effect.<br>
  We recommend using this only for debugging.

### Shell scale \[Per shell\]

Settings related to the character's display scale.

- **Scale balloon together with shell**<br>
  Scales the balloon by the same amount as the shell.<br>
  If the shell's `descript.txt` contains `balloon.syncscale,1`, this is fixed in the checked state and cannot be changed.
- **Interpolation when scaling (slow)**<br>
  Determines whether to use interpolation to improve appearance when scaling.<br>
  When ON, this is relatively slow but improves appearance.
- **Balloon interpolation (somewhat slow)**<br>
  Determines whether to use interpolation to improve the balloon's appearance when scaling.<br>
  When ON, this is relatively slow, but turning it OFF may make text difficult to read.

### Free character movement \[Per shell\]

Determines whether the character can be **dragged** freely to any position.

- **Always allow free movement**<br>
  Always allows free movement.
- **Ghost setting**<br>
  Leaves the decision to the ghost.
- **Always restrict**<br>
  Keeps the character snapped to the bottom of the screen.

### Bring to front when talking

Determines whether the ghost comes to the front when it talks while behind other windows.

- **Bring to front**<br>
  Brings the ghost to the front.
- **Except during updates**<br>
  Brings the ghost to the front, except for talk during updates.
- **Do not bring to front**<br>
  Does not bring the ghost to the front (or rather, does not force it to the front).
- **Send to back after talking**<br>
  When checked, sends the ghost behind other windows after it finishes talking.

## Buttons at the bottom

You can perform other operations while this dialog is open. Changes are saved and applied to the ghost when you press Apply or OK, or when you close the dialog.

- **Default settings...**<br>
  Opens the [Ghost(2)](ghost2.md) page of the Preferences dialog.<br>
  The settings on Ghost(2) are the defaults for Ghost preferences (used when a setting is unset).
- **Reset(&R)**<br>
  Restores all settings to their defaults.<br>
  You can configure the defaults under [Ghost(2)](ghost2.md) in Preferences.
- **Apply(&A)**<br>
  Saves the current settings.
- **OK**<br>
  Saves the current settings and closes the dialog.
