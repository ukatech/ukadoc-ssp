# Options: Save data

This page explains the Save data page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

On this page, you can configure settings to share ghost save data between multiple computers. Save data is transferred between computers through a synced folder, such as OneDrive or Dropbox.

!!! tip "ヒント"

    This page is marked “Dev Preview” to indicate that the feature is still in development. Its behavior and settings may change in the future.

## Settings

- **Enable save data sharing**<br>
  Enables sharing of ghost save data. It is disabled by default.<br>
  While sharing is disabled, you cannot change the destination settings below.
- **Folder in use**<br>
  The field below the checkbox displays the path to the folder determined by the currently selected destination. It is blank when sharing is disabled.<br>
  If the destination is unavailable (for example, if the service cannot be found or the custom folder does not exist), “\[ERROR\]” is displayed and save data is not shared.

### Destination

Select a folder for save data from the list. You can only select one when “Enable save data sharing” is checked.

- **OneDrive・OneDrive Business・DropBox・DropBox Business**<br>
  SSP automatically finds and uses the corresponding synced folder on your computer. If you select a service that cannot be found, “\[ERROR\]” is displayed.<br>
  Save data is placed in `SSP\` under the synced folder for OneDrive, or in `Apps\SSP\` for Dropbox. If this folder does not exist, SSP creates it.
- **Other cloud services registered with Windows**<br>
  On Windows 10 and later, services other than OneDrive and Dropbox that are registered with Windows as synced folders also appear in the list under their Windows display names.<br>
  As with OneDrive, save data is placed in `SSP\` under the synced folder.
- **\[Custom Config\]**<br>
  Specify a folder of your choice. This is the last item in the list. When selected, you can enter a folder path in the field below. You can also select a folder using the “Browse...” button.<br>
  Save data is placed directly in the specified folder (a folder such as `SSP\` is not created). If you specify a folder that does not exist, “\[ERROR\]” is displayed.

## How save data sharing works

When sharing is enabled, SSP transfers save data when a ghost starts and exits. One file named `ゴーストのID.ssg` is created in the destination folder for each ghost.

- **When a ghost starts**<br>
  If there is no `.ssg` file in the destination, SSP treats it as the first startup and does nothing.<br>
  If there is one, SSP compares the save time recorded in the `.ssg` file with the most recent modification time of the save data on the computer. It replaces the computer's save data with the destination's contents only if the destination is more than 5 seconds newer.
- **When a ghost exits**<br>
  SSP exports the computer's save data to the destination as an `.ssg` file. If a file with the same name already exists there, it is replaced.
- **When the computer's data is newer**<br>
  At startup, if the computer's save data is more than 5 seconds newer than the destination's, SSP does not replace it. In this case, an error saying “save data conflict detected” appears in the error log of the [Script log](../dev/scriptlog.md#エラーログ). If the name of the computer where the data was saved is available, it is also included.

In addition to the save date and time and the computer name, the `.ssg` file contains compressed copies of the following files from the ghost's `ghost\master\` folder (files that do not exist are omitted).

`yaya_variable.cfg`・`aya_variable.cfg`・`satori_savedata.txt`・`dict-save.txt`・`dict-save2.txt`・`dict-keeps-savedata.txt`・`Dict-KEEPSs.txt`・`save.dat`・`savedata1.dat` through `savedata5.dat`・`savedata.adb`・`savedata.asv`

!!! tip "ヒント"

    Save data sharing does not work in [read-only mode](../functions/option.md).

## Buttons at the bottom

- **Help**<br>
  Opens the help page for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark in the upper-right corner of the dialog does the same thing.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark in the upper-right corner of the dialog does the same thing.
