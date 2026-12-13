# Options menu

The submenu opened from “Options” in the right-click menu is called the Options menu.<br>
It contains items for opening the SSP-wide settings dialog (Preferences) and the Ghost preferences dialog, as well as toggles for Window mode, the proxy, and other settings.

The Options menu is only available in the [right-click menu](../howto/rclick.md) on the sakura side (main character). It does not appear in the menu on the unyuu side (sub-character).<br>
Even if the shell is off-screen, you can open the same menu by **right-clicking** the ghost’s icon in the system tray.

## List of items

The items are listed in menu order. “Scope” indicates what is affected by changes made using each item.

| Item | Description | Scope |
|---|---|---|
| [Preferences...](#本体設定) | Opens the SSP Preferences dialog. | All of SSP |
| [Ghost preferences...](#ゴーストごとの設定) | Opens the Ghost preferences dialog. | That ghost |
| [Window mode - Off / All ghosts / Each ghost](#ウインドウモード) | Controls whether ghosts are displayed together in a window. | All of SSP |
| [Enable proxy](#プロキシサーバを有効にする) | Toggles whether to use a proxy server. | All of SSP |
| [Set default charset](#文字コード設定) | Specifies the character encoding used by the ghost. | That ghost |
| [Raise AI talk from SHIORI](#話すタイミングをゴースト任せ) | Toggles whether the ghost decides when to talk. | That ghost |
| [Old specification support](#旧仕様サポート) | Switches to behavior intended for ghosts using the old specification. | That ghost |

The last 2 items appear under the “[Compatibility]” heading in the menu, which cannot be selected.

## Item names and availability

### Item names changed by ghosts

The names of items in the Options menu may vary depending on the ghost (their positions do not change).<br>
A ghost can use SHIORI resources to change item names (such as `configurationbutton.caption`; the name of the whole menu is `configurationrootbutton.caption`) or make items unavailable.

If you find this confusing, turn on “Do not use ghost-defined menus” under “[Ghost (1)](ghost.md)” in Preferences. This ignores the ghost’s settings and displays the menu with the standard item names and availability.

### When items are unavailable

Preferences and Ghost preferences are always available, regardless of the ghost’s state. Other items may become unavailable in the following cases. This is not a malfunction.

- **The 3 Window mode items**<br>
  These cannot be selected on Windows 7 or earlier due to OS limitations. “Off” remains checked.
- **Old specification support**<br>
  This cannot be selected for ghosts that SSP identifies as using the new specification.
- **Raise AI talk from SHIORI**<br>
  This cannot be selected while “Old specification support” is on, and remains unchecked.

## Item descriptions

### Preferences

Opens the SSP Preferences dialog.<br>
Settings are divided into multiple pages by category.<br>
⇒ See the following pages for details on each item.

- [General](ippan.md)
- [Ghost (1)](ghost.md)
- [Ghost (2)](ghost2.md)
- [Folders](folder.md)
- [Display](disp.md)
- [Talk/Balloon](talk.md)
- [Save data](saveshare.md)
- [Speech recognition/Voice synthesis](dictation.md)
- [Connection (1)](conn1.md)
- [Connection (2)](conn2.md)
- [POP](pop.md)
- [External applications](extprog.md)
- [IM](im.md)
- [Internationalization](i18n.md)
- [Streaming](streamingtool.md)
- [Advanced settings](advanced.md)
- [Development/Other](dev.md)

### Ghost preferences

Opens a dialog for settings specific to the ghost whose menu is open. If the dialog is already open, it is brought to the front instead of opening a new one.<br>
⇒ See the [details page](eachghost.md) for more information.

### Window mode

Controls “Window mode,” which displays ghosts together in a window.<br>
Choose from “Window mode - Off,” “Window mode - All ghosts” (all ghosts in one window), and “Window mode - Each ghost” (one window per ghost). The current state is checked.<br>
⇒ See the “[Window mode](../functions/windowmode.md)” page for more information.

### Enable proxy

A simple switch for choosing whether to use a proxy server. The item is checked while the proxy is in use.<br>
You can configure proxy server details under “[Connection (1)](conn1.md)” in Preferences. This item toggles the same setting as the “Use a proxy server” checkbox there.

Selecting this item turns off “Automatically use Windows settings.”<br>
When enabled, it uses the proxy type that was in use when it was last turned off (HTTP if none was recorded).

### Set default charset

Opens a dialog where you can specify the character encodings used for communication with SHIORI, MAKOTO, PIRO (OLD), and SCRIPT (OLD), and for loading files, for the ghost whose menu is open.<br>
These are normally detected automatically, so there is no need to set them, but this may be useful when using a non-Japanese version of Windows, for example.

- Items left at “Auto” have no ghost-specific setting and follow “Default character encoding” under “[Internationalization](i18n.md)” in Preferences.
- Press “OK” to apply the changes immediately.

### Raise AI talk from SHIORI

You can generally leave this ON (checked). It is ON by default, and the setting is saved separately for each ghost.<br>
When running an older ghost, turning this OFF may allow it to talk on its own.

This item cannot be selected while “Old specification support” is ON, and it will be unchecked.

### Old specification support

You can generally leave this OFF (unchecked). The setting is saved separately for each ghost.<br>
When running an older ghost, turning this ON may allow it to talk.<br>
Conversely, if something is behaving strangely, this may be ON. Try turning it OFF.

- While ON, SSP loads and uses files for ghosts using the old specification, such as `song.txt`, script definition files, and timing definitions.
- When you first start a ghost for which SSP cannot determine whether it uses the new or old specification, a dialog may appear saying, “This ghost appears to use the old specification. Switch to compatibility mode automatically?” Select “Yes” to turn this item ON.
