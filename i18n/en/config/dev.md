# Settings: Development/Other

This page explains the Development/Other page of the dialog opened by selecting Preferences in the Options submenu of the right-click menu.

This page contains settings for development and other specialized purposes.

!!! tip "ヒント"

    This page is not displayed unless you turn on "Enable developer features" in the [General](ippan.md) settings.

These settings may need to be changed for development or other special cases, but the defaults are suitable for all other situations.<br>
<strong>Do not change these settings unless you specifically need to.</strong>

## Settings

- **Change FMO name**<br>
  Changes the name of the FMO that lists currently running ghosts.<br>
  The default name, Sakura, is normally suitable.<br>
  Clearing the checkbox restores the default name, Sakura. The changed name is applied to the FMO when you leave this page.
- **Create update files or a NAR when a folder is dropped**<br>
  Determines what happens when you drag and drop a folder onto a ghost.<br>
  When this is on, you can choose whether to notify the ghost or run a development command, which is useful during development.<br>
  This setting is also turned on when you first turn on "Enable developer features" in [General](ippan.md).
- **Keep old files during network updates**<br>
  Keeps files temporarily created during a network update instead of deleting them.<br>
  This can be used to investigate problems that occurred during a network update.
- **Exclude read-only files from updates**<br>
  If a file targeted by a network update has the read-only attribute, leaves it unchanged instead of updating it.
- **Hide when the surface does not exist**<br>
  Hides the ghost's window when a surface specified by a script does not exist (normally, the default surface is displayed).<br>
  This can be used to investigate problems in a ghost's scripts.
- **Pretend Materia is running**<br>
  Creates the mutex "sakura" and behaves as if Materia were running.<br>
  This may allow software designed to work only with Materia to run.
- **Suppress Vanish (uninstall)**<br>
  Prevents Vanish (uninstall) from being fully executed.<br>
  This can be used to prevent accidental execution of Vanish during ghost development.<br>
  This checkbox has three states. Neither the checked state (\[✓\]) nor the gray state (\[—\]) allows Vanish to delete the ghost's folder. In the checked state, if developer features are enabled, an attempt to run Vanish displays "Uninstallation is suppressed by settings" and stops immediately. In the gray state, no such message is displayed, and only the folder deletion is skipped.
- **Disable multiple-instance lock**<br>
  Normally, only one instance of SSP can run on a machine. Disable this lock if you want to run multiple instances, for example, to keep development and other uses separate.<br>
  However, SSP is not designed for multiple instances, so some problems may occur.<br>
  The setting is saved immediately and takes effect the next time SSP is started.<br>
  Also, if NAR files are associated with SSP, you will no longer be able to install them by opening them (drag and drop still works).
- **Use a version control tool for updates when available**<br>
  If a version control tool is used to manage a ghost, launches it to perform an update instead of a normal network update. Enabled by default.<br>
  This option cannot be selected if no version control tool is found. You can specify the tool to use in [External applications](extprog.md).
- **Notify errors at level \[XXX\] or higher**<br>
  Displays a balloon from the task tray icon when an error at or above the selected level occurs. Choose from 1.Info, 2.Notice, 3.Warning, 4.Error, and 5.Critical.<br>
  Ghost developers are advised to enable notifications for NOTICE or at least WARNING and above during development.<br>
  See the [Script log](../dev/scriptlog.md#エラーログ) page for an explanation of the notification levels.
- **Use exception handler**<br>
  If you are helping with debugging or developing a ghost, turning this off allows SSP to "crash properly" on memory access violations and similar errors.<br>
  If SSP crashes frequently, turning this on may help somewhat, but it is not recommended during development. Enabled by default.
- **Include test versions in automatic updates**<br>
  Includes test versions when checking for updates. This lets you automatically obtain test versions of the next major release, for example.

### Update definition files

Choose whether to output updates2.dau, updates.txt, or both. The default is both. You cannot clear both checkboxes; if you clear the only selected checkbox, the other one is selected automatically.

- **Always use UTF-8 encoding**<br>
  Always outputs filenames in UTF-8 when they contain multibyte characters.<br>
  This can resolve garbled text at the source, and recent versions of SSP detect the encoding automatically, so it should not cause problems, but compatibility issues may occur in older environments.
- **Cache file hash calculations**<br>
  Reuses hash calculation results from old update definition files where possible.<br>
  This may speed up update definition generation somewhat when there are many files, but it reduces reliability.

### NAR output location

Sets the path where the NAR creation feature outputs NAR files.

- **Specify each time**<br>
  Specify the destination and filename each time.
- **Same as folder**<br>
  Creates the NAR in the same location as the ghost's folder.
- **Specified folder**<br>
  Always creates the NAR inside the specified folder. Use the "Browse..." button to select a folder. If you specify a folder that does not exist, the setting is not saved and reverts to "Specify each time".

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark at the top right of the dialog does the same thing.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark at the top right of the dialog does the same thing.
