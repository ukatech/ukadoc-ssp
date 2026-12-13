# Options menu

The submenu opened from “Options” in the right-click menu is called the Options menu.<br>
It contains items for opening the SSP-wide settings dialog (Preferences) and the Ghost preferences dialog, as well as switches for Window mode, the proxy, and other settings.

The Options menu is only available in the [right-click menu](../howto/rclick.md) on the Sakura side (main character). It does not appear in the menu on the Unyu side (sub-character).<br>
Even if the shell is off-screen, you can open the same menu by **right-clicking** the ghost's icon in the task tray.

## List of items

Items are listed in menu order. “Scope” shows what each item affects.

| Item | Description | Scope |
|---|---|---|
| [Preferences...](#本体設定) | Opens the SSP Preferences dialog. | All of SSP |
| [Ghost preferences...](#ゴーストごとの設定) | Opens the Ghost preferences dialog. | This ghost |
| [Window mode - Off / All ghosts / Each ghost](#ウインドウモード) | Switches whether ghosts are displayed together in a window. | All of SSP |
| [Enable proxy](#プロキシサーバを有効にする) | Switches whether to use a proxy server. | All of SSP |
| [Set default charset](#文字コード設定) | Specifies the character encodings used by the ghost. | This ghost |
| [Raise AI talk from SHIORI](#話すタイミングをゴースト任せ) | Switches whether the ghost controls when it talks. | This ghost |
| [Old specification support](#旧仕様サポート) | Enables behavior for ghosts using the old specification. | This ghost |

The last two items appear under the heading “[Compatibility]” in the menu. The heading itself cannot be selected.

## Item names and availability

### Item names changed by ghosts

The names of items in the Options menu may differ depending on the ghost (their positions stay the same).<br>
A ghost can use SHIORI resources to change item names (such as `configurationbutton.caption`; the name of the whole menu is `configurationrootbutton.caption`) or make items unavailable.

If you find this confusing, turn on “Do not use ghost-defined menus” under “[Ghost (1)](ghost.md)” in Preferences. This ignores the ghost's settings and displays the menu with standard item names and availability.

### When items are unavailable

Preferences and Ghost preferences are always available, regardless of the ghost's state. Other items may be unavailable in the following cases. This is not a malfunction.

- **The three Window mode items**<br>
  They are unavailable on Windows 7 or earlier due to OS limitations. “Off” remains checked.
- **Old specification support**<br>
  This is unavailable for ghosts that SSP identifies as using the new specification.
- **Raise AI talk from SHIORI**<br>
  While “Old specification support” is on, this item is unavailable and unchecked.

## Item descriptions

### Preferences

Opens the SSP Preferences dialog.<br>
Settings are divided into multiple pages by category.<br>
⇒ See the individual pages below for details on each item.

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

Opens a dialog for settings specific to the ghost whose menu you are using. If the dialog is already open, it is brought to the front instead of opening a new one.<br>
⇒ See the [details page](eachghost.md) for more information.

### Window mode

Switches “Window mode”, which displays ghosts together inside a window.<br>
Choose from “Window mode - Off”, “Window mode - All ghosts” (all ghosts in one window), and “Window mode - Each ghost” (one window per ghost). The current state is checked.<br>
⇒ See the “[Window mode](../functions/windowmode.md)” page for details.

### Enable proxy

This is a quick switch for using a proxy server. The item is checked while the proxy is in use.<br>
You can configure proxy server details under “[Connection (1)](conn1.md)” in Preferences. This item has the same effect as toggling the “Use a proxy server” checkbox there.

Selecting this item turns off “Automatically use Windows settings”.<br>
When enabled, it uses the proxy type that was in use when the setting was last turned off (HTTP if none was recorded).

### Set default charset

Opens a dialog where you can specify the character encoding used by the ghost whose menu you are using, separately for communication with SHIORI, MAKOTO, PIRO (OLD), and SCRIPT (OLD), and for loading files.<br>
Normally, these are detected automatically and do not need to be set, but the setting may be useful when using a non-Japanese version of Windows.

- Items left at “Auto” have no ghost-specific setting and follow “Default character encoding” under “[Internationalization](i18n.md)” in Preferences.
- Press “OK” to apply the settings immediately.

### Raise AI talk from SHIORI

You can generally leave this ON (checked). It is ON by default, and the setting is saved for each ghost.<br>
When running an older ghost, turning it OFF may make the ghost talk on its own.

While “Old specification support” is ON, this item is unavailable and unchecked.

### Old specification support

You can generally leave this OFF (unchecked). The setting is saved for each ghost.<br>
When running an older ghost, turning it ON may make the ghost talk.<br>
Conversely, if something is behaving strangely, this setting may be ON. Try turning it OFF.

- While ON, SSP loads and uses files for ghosts using the old specification (such as `song.txt`, script definition files, and timing definitions).
- When you first start a ghost that SSP cannot definitively identify as using the new or old specification, a dialog may appear saying, “This ghost appears to use the old specification. Switch to old compatibility mode automatically?” Select “Yes” to turn this item ON.
