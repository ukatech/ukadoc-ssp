# Settings: Development / Other

This page explains the "Development / Other" page of the dialog opened by selecting "Preferences" in the "Options" submenu of the right-click menu.

Use this page to configure development and other miscellaneous settings.

!!! tip "ヒント"

    These settings are not displayed unless "Enable developer features" is ON in the "[General](ippan.md)" settings.

These settings may need to be changed for development or other special circumstances, but the defaults are suitable in all other cases.<br>
<strong>Do not change these settings unless necessary.</strong>

## Settings

- **Change FMO name**<br>
  Changes the name of the FMO that lists currently running ghosts.<br>
  Normally, the default name Sakura is fine.
- **Create update files or NARs when a folder is dropped**<br>
  Determines what happens when a folder is dragged and dropped onto a ghost.<br>
  When this is ON during development, you can choose whether to notify the ghost or run a development command.
- **Keep old files during network updates**<br>
  Keeps files temporarily created during network updates instead of deleting them.<br>
  This can be used to investigate problems that occurred during a network update.
- **Do not update read-only files**<br>
  If a file subject to network updates has the read-only attribute, it is left unchanged.
- **Hide when the surface does not exist**<br>
  Hides the ghost's window when a surface specified by a script does not exist (normally, the default surface is displayed).<br>
  This can be used to investigate problems in a ghost's scripts.
- **Pretend Materia is running**<br>
  Creates the mutex "sakura" and behaves as though Materia is running.<br>
  This may allow software designed to run only with Materia to work.
- **Prevent Vanish (uninstall)**<br>
  Prevents Vanish (uninstall) from being executed under any circumstances.<br>
  This can be used to prevent accidentally executing Vanish while developing a ghost.
- **Disable multiple-instance lock**<br>
  Normally, only one instance of SSP can run on a machine. Disable this lock if you want to run multiple instances, for example, to separate development from other uses.<br>
  However, SSP itself is not designed for multiple instances, so some problems may occur.<br>
  Also, if NAR files are associated with SSP, you will no longer be able to install them by opening them (drag and drop remains available).
- **Use version control tools for updates when available**<br>
  If a version control tool is used to manage a ghost, launches it to perform an update instead of a normal network update.
- **Notify about errors at level \[XXX\] or higher**<br>
  Displays a balloon from the system tray icon when an error at or above the selected level occurs.<br>
  Ghost developers are advised to enable notifications for NOTICE or at least WARNING and above during development.<br>
  For the meaning of notification levels, see the "[Script log](../dev/scriptlog.md#エラーログ)" page.
- **Use exception handler**<br>
  If you are helping with debugging or developing a ghost, turning this OFF ensures that SSP "crashes properly" on memory access violations and similar errors.<br>
  Turning it ON may help somewhat if SSP crashes frequently, but it is not recommended during development.
- **Include test versions in automatic updates**<br>
  Includes test versions when checking for updates. This lets you automatically obtain test versions of the next major release, for example.

### Update definition files

Choose whether to output updates2.dau, updates.txt, or both.

- **Always use UTF-8 encoding**<br>
  Always outputs filenames in UTF-8 when they contain multibyte characters.<br>
  This resolves character corruption at its source, and recent versions of SSP automatically detect the encoding, but compatibility issues may arise in older environments.
- **Cache file hash calculations**<br>
  Reuses hash calculation results from old update definition files where possible.<br>
  This may speed up update definition generation somewhat when there are many files, but reduces reliability.

### NAR output location

Set the path where the NAR creation feature outputs NAR files.

- **Specify each time**<br>
  Specify the destination and filename each time.
- **Same as folder**<br>
  Creates the NAR in the same location as the ghost's folder.
- **Specified folder**<br>
  Always creates the NAR inside the specified folder.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark in the upper-right corner of the dialog does the same.
