# Settings: Folders

This page describes the Folders page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

On this page, you can configure the folders containing files for ghosts, balloons, and other content.

## About folder settings

Normally, files for ghosts and other content are placed in specific locations under the folder containing SSP.<br>
However, these settings let you place them wherever you like.

You can configure folders for ghosts, balloons, headlines, and plugins separately.<br>
The basic procedure is the same for each, so they are explained together below.

Click Edit to [open a dialog where you can add, remove, edit, and reorder folders (see below for details)](#フォルダ設定ダイアログ).

Click Reload to rescan the folders.<br>
Folders are reloaded automatically when you edit them, but click this if a folder is not recognized due to a problem, or if you have manually changed its contents and want SSP to rescan it.

## Folder settings dialog

![Folder settings dialog](../assets/screenshots/config/folder/1.png)<br>
By registering folders in the folder settings dialog, you can have SSP load the ghosts, balloons, and other content in those folders.<br>
You can register folders using the [buttons](#ボタン), or add them directly by **dragging and dropping** them.

### List

The upper half of the dialog contains the list of folders to load.<br>
Select a folder to use the [buttons](#ボタン) and [individual folder settings](#フォルダ個別設定) for it.<br>
You can also **double-click** a folder or **click** the checkbox to its left to clear the check mark and temporarily exclude that folder from loading.

Click a selected folder's name again to change its display name from the folder's actual name.

!!! tip "ヒント"

    If the icon to the left of an item in the list is 【![Check mark indicating a running ghost](../assets/screenshots/config/folder/2.png)】, a ghost or other content in that folder is currently running.<br>
    In this state, you cannot exclude the folder from loading or change its path.

### Buttons

- **Add**<br>
  Opens a folder selection dialog and adds the selected folder to the list of folders to load.
- **Change**<br>
  Changes the selected folder's path by letting you choose another folder in a folder selection dialog.
- **Edit**<br>
  Opens an input box where you can change the selected folder's path by entering it directly.<br>
  Normally, paths specified with Add or Change are saved as absolute paths if they point outside the folder containing ssp.exe. Use this option if, for some reason, you need a relative path.
- **Remove**<br>
  Removes the selected folder from the list of folders to load.<br>
  The folder itself is not deleted.
- **▲・▼**<br>
  Moves the selected folder up or down in the list of folders to load.<br>
  Order matters because the first enabled folder takes priority for installation and some ghost launch operations.<br>
  The order also determines how folders appear in menus.

### Individual folder settings

!!! tip "ヒント"

    These settings apply only to ghosts.

- **Exclude from random switching**<br>
  When checked, ghosts in that folder will not be selected as targets for automatic ghost switching.<br>
  They are excluded from both [random automatic switching in Preferences](ghost.md#ゴースト自動切換) and random switching commands issued by ghosts.
- **Do not automatically check headlines, mail, etc.**<br>
  When checked, headlines, mail, and similar items are not checked automatically while a ghost in that folder is running.
- **Disable automatic switching**<br>
  When checked, ghosts in that folder will not be switched to other ghosts by [automatic switching in Preferences](ghost.md#ゴースト自動切換).
- **Do not update automatically at startup**<br>
  When checked, ghosts in that folder will not be [updated automatically at startup](ghost.md#ネットワーク更新).

## Other settings

- **Choose the installation folder**<br>
  When installing new content with multiple folders configured for loading, lets you choose which folder to install it in.<br>
  If only 1 folder is configured for loading, content is installed there automatically regardless of this setting.
- **Choose folders to use at startup**<br>
  Lets you enable or disable folders to be recognized at startup, and add or remove folders to load.<br>
  This lets you switch folders as needed, for example if you have a large amount of content installed or use separate folders for development and testing.
- **Temporary file location**<br>
  Sets where SSP creates temporary files for tasks such as extracting NAR files and caching headlines/RSS.<br>
  You can leave this at the default unless you have a specific reason to change it.<br>
  Click Default to restore the default setting (`SSP\temp\`).<br>
  Click Browse... to open a folder selection dialog.
- **NAR file download location**<br>
  Sets the folder where SSP downloads and saves nar files when you install ghosts or other content by dragging and dropping a URL onto SSP.<br>
  You can leave this at the default unless you have a specific reason to change it.<br>
  Click Default to restore the default setting (`SSP\nar\`).<br>
  Click Browse... to open a folder selection dialog.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” in the upper-right corner of the dialog does the same.
