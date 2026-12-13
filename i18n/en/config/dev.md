# Preferences: Development/Other

This page explains the Development/Other page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

On this page, you can configure settings for development and other specialized purposes.

!!! tip "ヒント"

    These settings are only displayed if you turn on "Enable developer features" in the [General](ippan.md) settings.

These settings may be needed for development or other special cases, but the defaults are fine in all other cases.<br>
<strong>Do not change these settings unless you have a specific need to do so.</strong>

## Settings

- **Change FMO name**<br>
  Changes the name of the FMO that lists currently running ghosts.<br>
  The default name, Sakura, is normally fine.<br>
  Clear the checkbox to restore the default name, Sakura. The new name is applied to the FMO when you leave this page.
- **Create update files or NAR when a folder is dropped**<br>
  Determines what happens when you drag and drop a folder onto a ghost.<br>
  During development, turn this on to choose whether to notify the ghost or run a development command.<br>
  This setting is also turned on when you first turn on "Enable developer features" under [General](ippan.md).
- **Keep old files during network update**<br>
  Keeps files temporarily created during a network update instead of deleting them.<br>
  This can be used to investigate problems that occur during a network update.
- **Do not update read-only files**<br>
  Leaves files marked as read-only unchanged during a network update.
- **Hide when a surface does not exist**<br>
  Hides the ghost's window when a surface specified by a script does not exist (normally, the default surface is displayed).<br>
  This can be used to investigate problems in a ghost's scripts.
- **Pretend Materia is running**<br>
  Creates the mutex "sakura" and behaves as if Materia were running.<br>
  This may allow software designed to work only with Materia to run.
- **Suppress Vanish (uninstall)**<br>
  Prevents Vanish (uninstall) from being fully executed.<br>
  This can prevent accidental execution of Vanish during ghost development.<br>
  This checkbox has three states. In both the checked (\[✓\]) and gray (\[—\]) states, Vanish will not delete the ghost's folder. In the checked state, if developer features are enabled, attempting to run Vanish displays "Uninstallation is suppressed by a setting" and stops the operation immediately. In the gray state, no such message is displayed, and only folder deletion is suppressed.
- **Disable multiple-instance lock**<br>
  Normally, only one instance of SSP can run on a machine. Disable this lock if you want to run multiple instances, for example, to separate development from other uses.<br>
  However, SSP is not designed for multiple instances, so some problems may occur.<br>
  The setting is saved immediately and takes effect the next time you launch SSP.<br>
  Also, if NAR files are associated with SSP, you will no longer be able to install them by opening them (drag and drop is still available).
- **Use a version control tool for updates when available**<br>
  If a version control tool is used to manage a ghost, launches it to perform an update instead of the usual network update. This is enabled by default.<br>
  This option cannot be selected if no version control tool is found. You can specify the tool under [External applications](extprog.md).
- **Notify errors at level \[XXX\] or higher**<br>
  Displays a balloon from the system tray icon when an error at or above the selected level occurs. Choose from 1.Info, 2.Notice, 3.Warning, 4.Error, and 5.Critical.<br>
  Ghost developers are advised to enable notifications for NOTICE or at least WARNING and above during development.<br>
  See the [Script log](../dev/scriptlog.md#エラーログ) page for the meaning of the notification levels.
- **Use exception handler**<br>
  If you are helping with debugging or developing ghosts, turn this off so that SSP will properly crash on memory access violations and similar errors.<br>
  If SSP crashes frequently, turning this on may help somewhat, but it is not recommended during development. This is enabled by default.
- **Include test versions in automatic updates**<br>
  Includes test versions when checking for updates. This lets you automatically obtain test versions of the next major release, for example.

### Update definition files

Choose whether to output updates2.dau, updates.txt, or both. Both are selected by default. You cannot clear both checkboxes; if you clear the only selected checkbox, the other one is selected automatically.

- **Always use UTF-8 encoding**<br>
  Always outputs filenames in UTF-8 when they contain multibyte characters<br>
  This can eliminate garbled text, and recent versions of SSP detect the encoding automatically, so it should not cause problems. However, compatibility issues may occur in older environments.
- **Cache file hash calculations**<br>
  Reuses hash values from old update definition files whenever possible.<br>
  This may make generating update definitions somewhat faster when there are many files, but reduces reliability.

### NAR output location

Set the path where the NAR creation feature outputs NAR files.

- **Specify each time**<br>
  Specify the destination and filename each time.
- **Same as folder**<br>
  Creates the NAR in the same location as the folder of the ghost being packaged.
- **Specified folder**<br>
  Always creates the NAR in the specified folder. You can select a folder with the "Browse..." button. If you specify a folder that does not exist, the setting is not saved and reverts to "Specify each time".

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark in the upper-right corner of the dialog does the same.
