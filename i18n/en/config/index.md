# Options menu

The submenu opened from "Options" in the right-click menu is called the Options menu.<br>
It contains items for opening the SSP-wide settings dialog (Preferences) and the Ghost preferences dialog, as well as items for quickly switching Window mode, proxy settings, and more.

The Options menu is only available in the [right-click menu](../howto/rclick.md) on the sakura side (the main character). It does not appear in the menu on the unyuu side (the sub-character).<br>
Even if the shell is off-screen, you can open the same menu by **right-clicking** the ghost's icon in the system tray.

## List of items

Items are listed in menu order. "Scope" indicates what is affected by changes made with each item.

| Item | Description | Scope |
|---|---|---|
| [Preferences...](#本体設定) | Opens the SSP Preferences dialog. | All of SSP |
| [Ghost preferences...](#ゴーストごとの設定) | Opens the Ghost preferences dialog. | That ghost |
| [Window mode - Off / All ghosts / Each ghost](#ウインドウモード) | Switches whether ghosts are displayed together in windows. | All of SSP |
| [Enable proxy](#プロキシサーバを有効にする) | Switches whether to use a proxy server. | All of SSP |
| [Set default charset](#文字コード設定) | Specifies the character encoding used by the ghost. | That ghost |
| [Raise AI talk from SHIORI](#話すタイミングをゴースト任せ) | Switches whether the ghost controls when it talks. | That ghost |
| [Old specification support](#旧仕様サポート) | Switches to behavior intended for ghosts using the old specification. | That ghost |

The last two items appear in the menu under the "[Compatibility]" heading, which cannot be selected.

## Item names and availability

### Item names changed by ghosts

Item names in the Options menu may differ depending on the ghost (their positions do not change).<br>
A ghost can use SHIORI resources to change item names (such as `configurationbutton.caption`; the name of the entire menu is `configurationrootbutton.caption`) or make items unavailable.

If you find this confusing, turn on "Do not use ghost-defined menus" under "[Ghost (1)](ghost.md)" in Preferences. This ignores the ghost's settings and displays the menu with the default item names and states.

### When items are unavailable

Preferences and Ghost preferences are available regardless of the ghost's state. Other items may be unavailable in the following cases. This is not a malfunction.

- **The three Window mode items**<br>
  These cannot be selected on Windows 7 or earlier due to OS limitations. In this case, "Off" remains checked.
- **Old specification support**<br>
  This cannot be selected for ghosts that SSP identifies as using the new specification.
- **Raise AI talk from SHIORI**<br>
  While "Old specification support" is on, this item is unchecked and cannot be selected.

## Item descriptions

### Preferences

Opens the SSP Preferences dialog.<br>
Settings are divided into multiple pages by category.<br>
⇒ See the individual pages below for details on each setting.

- [General](ippan.md)
- [Ghost (1)](ghost.md)
- [Ghost (2)](ghost2.md)
- [Folders](folder.md)
- [Display](disp.md)
- [Talk/Balloon](talk.md)
- [Speech recognition/Voice synthesis](dictation.md)
- [Connection (1)](conn1.md)
- [Connection (2)](conn2.md)
- [POP](pop.md)
- [External applications](extprog.md)
- [IM](im.md)
- [Internationalization](i18n.md)
- [Streaming](streamingtool.md)
- [Development/Other](dev.md)

### Ghost preferences

Opens a dialog for settings specific to the ghost whose menu you opened. If the dialog is already open, it is brought to the front instead of opening a new one.<br>
⇒ See the [details page](eachghost.md) for more information.

### Window mode

Switches "Window mode", which displays ghosts together in windows.<br>
Choose from "Window mode - Off", "Window mode - All ghosts" (all ghosts in one window), and "Window mode - Each ghost" (one window per ghost). The current state is checked.<br>
⇒ See the "[Window mode](../functions/windowmode.md)" page for more information.

### Enable proxy

A quick switch for whether to use a proxy server. The item is checked while a proxy is in use.<br>
You can configure proxy server details under "[Connection (1)](conn1.md)" in Preferences. This item does the same thing as the "Use a proxy server" checkbox there.

Selecting this item turns off "Automatically use Windows settings".<br>
When enabled, it uses the proxy type that was in use when it was last turned off (HTTP if none is recorded).

### Set default charset

Opens a dialog where you can specify the character encodings used by the ghost whose menu you opened for communication with SHIORI, MAKOTO, PIRO (OLD), and SCRIPT (OLD), and for loading files.<br>
These are normally detected automatically, so you do not need to configure them, but this may be useful when using a non-Japanese version of Windows.

- Items left at "Automatic" have no ghost-specific setting and follow "Default character encoding" under "[Internationalization](i18n.md)" in Preferences.
- Click "OK" to apply changes immediately.

### Raise AI talk from SHIORI

You can generally leave this on (checked). It is on by default, and the setting is saved for each ghost.<br>
When running an old ghost, turning this off may make it talk on its own.

While "Old specification support" is on, this item cannot be selected (it will be unchecked).

### Old specification support

You can generally leave this off (unchecked). The setting is saved for each ghost.<br>
When running an old ghost, turning this on may make it talk.<br>
Conversely, if something is behaving strangely, this may be on. Try turning it off.

- While this is on, SSP loads and uses files used by ghosts based on the old specification (such as `song.txt`, script definition files, and timing definitions).
- When you start a ghost for the first time and SSP cannot determine whether it uses the new or old specification, a dialog may appear saying, "This ghost appears to use the old specification. Switch to old compatibility mode automatically?" Select "Yes" to turn this item on.
