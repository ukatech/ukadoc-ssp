# Preferences: Folders

This page explains the Folders page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

On this page, you can configure the folders where files such as ghosts and balloons are stored.

## About folder settings

Normally, files such as ghosts are stored in specific locations under the folder containing SSP.<br>
However, you can use these settings to place them wherever you like.

You can configure folders for ghosts, balloons, headlines, and plugins separately.<br>
The basic procedure is the same for all of them, so they are explained together below. Ghosts and balloons also have a "Select folders to use at startup" option, described later.

Clicking the "Edit" button [opens a dialog](#フォルダ設定ダイアログ) where you can add, delete, edit, and reorder folders (see below for details).

The "Reload" button lets you rescan each folder.<br>
Folders are automatically reloaded when you edit them, but use this button if a folder is not recognized for some reason or if you want SSP to rescan its contents after you have changed them manually.

## Folder settings dialog

![Folder settings dialog](../assets/screenshots/config/folder/1.png)<br>
Registering folders in the folder settings dialog allows SSP to load ghosts, balloons, and other items in those folders.<br>
You can register folders using the [buttons](#ボタン) or add them directly by **dragging and dropping** them.

### List

The top half of the dialog contains a list of folders to load.<br>
Select a folder to operate on it using the [buttons](#ボタン) or [per-folder settings](#フォルダ個別設定).<br>
You can also **double-click** a folder or **click** the checkbox to its left to clear the checkmark and temporarily exclude that folder from loading. If only one folder is enabled, you cannot exclude it.

When the recorded path differs from the actual path, the path column displays "recorded path -> actual path". If a folder cannot be found, it is shown with a special icon, and its per-folder settings cannot be changed. Folders added temporarily through startup options or other means are marked with "(temporary)" after the path. These folders are not saved, and cannot be changed, deleted, or reordered.

You can also click the name of an already selected folder to change its display name from the folder's actual name.

!!! tip "ヒント"

    If the icon to the left of the list is 【![Checkmark indicating a running ghost](../assets/screenshots/config/folder/2.png)】, a ghost or other item in that folder is currently running.<br>
    In this state, you cannot exclude the folder from loading or change its path.

Click "OK" at the bottom right of the dialog to save your changes, or "Cancel" to discard them.

### Buttons

- **Add**<br>
  Opens a folder selection dialog and adds the selected folder to the list of folders to load.
- **Change**<br>
  Opens a folder selection dialog so you can select a new folder and change the path of the selected folder.
- **Edit**<br>
  Opens an input box where you can directly enter a new path for the selected folder.<br>
  Normally, paths specified with Add or Change are saved as absolute paths if they point outside the folder containing ssp.exe. Use this option if, for some reason, an absolute path would cause a problem and you need a relative path instead.
- **Delete**<br>
  Removes the selected folder from the list of folders to load.<br>
  This does not delete the folder itself.
- **▲・▼**<br>
  Moves the selected folder within the list of folders to load. You cannot press ▲ at the top or ▼ at the bottom.<br>
  Pay attention to the order: the first enabled folder takes priority for installation and some ghost launch operations.<br>
  The order also affects the order in which items appear in menus.

### Per-folder settings

!!! tip "ヒント"

    "Exclude from random switching" applies to ghosts and balloons. The other three options apply only to ghosts.

- **Exclude from random switching**<br>
  When checked, ghosts in this folder will not be selected as targets for automatic ghost switching.<br>
  They will also be excluded from random switching commands issued by ghosts, as well as from [random automatic switching in Preferences](ghost.md#ゴースト自動切換).<br>
  When enabled for a balloon folder, balloons in that folder will be excluded from random balloon switching.
- **Do not automatically check headlines, mail, etc.**<br>
  When checked, headlines, mail, and similar items will not be checked automatically while a ghost in this folder is running.
- **Do not switch automatically**<br>
  When checked, ghosts in this folder will not switch to other ghosts through [automatic switching in Preferences](ghost.md#ゴースト自動切換).
- **Do not update automatically at startup**<br>
  When checked, ghosts in this folder will not be [updated automatically at startup](ghost.md#ネットワーク更新).

## Other settings

- **Select the destination folder during installation**<br>
  When multiple folders are configured for loading, this lets you choose which folder to use when installing something new.<br>
  If only one folder is loaded, items are automatically installed in that folder regardless of this setting.
- **Select folders to use at startup**<br>
  Lets you enable or disable folders to be recognized at startup, and add or remove folders to load. This option is available only for ghosts and balloons.<br>
  You can switch folders as needed if you have many items installed or use separate folders for development and testing.
- **Temporary file location**<br>
  Sets where SSP creates temporary files used for tasks such as extracting NAR files and caching headlines/RSS.<br>
  Unless you have a reason to change it, you can leave it at the default setting.<br>
  Click "Default" to restore the default setting (`SSP\temp\`).<br>
  Click "Browse..." to open a folder selection dialog.
- **NAR file download location**<br>
  Sets the folder where nar files are downloaded and saved when you install ghosts or other items by dragging and dropping a URL onto SSP.<br>
  Unless you have a reason to change it, you can leave it at the default setting.<br>
  Click "Default" to restore the default setting (`SSP\nar\`).<br>
  Click "Browse..." to open a folder selection dialog.

## Bottom buttons

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" icon at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" icon at the top right of the dialog does the same.
