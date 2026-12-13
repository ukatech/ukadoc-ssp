# Frequently asked questions

Here are answers to common questions about SSP, based on information known when this help was written.<br>
Please check here before asking a question.

- [Questions about usage](#操作方法などの質問)
- [Questions about problems and unusual behavior](#不具合あやしい動作についての質問)
- [Other questions](#その他の質問)

## Questions about usage

### Q: A balloon or shell has gone off-screen, and I can't bring it back.

**A1:** You can bring it back using the [keyboard shortcuts](../functions/shortcut.md) for "Reset shell position" (Ctrl - Shift - F12) and "Reset balloon position" (Ctrl - Shift - F10).<br>
You can also run these commands from the [Utilities menu](../functions/index.md) in the right-click menu. If the shell is off-screen, **right-click** the ghost's icon in the task tray to open the same menu.<br>
However, this method does not work for ghosts whose position is incorrect when first launched. In that case, contact the ghost's author.

### Q: I have so many ghosts (or balloons) that it's hard to find them in the menu. Is there an easier way?

**A1:** Have you tried [organizing them into folders](../config/folder.md)?<br>
This also divides the menu into submenus for each folder, which should make things easier to find.<br>
![Example of a ghost menu organized into folders](../assets/screenshots/config/folder/3.png)

**A2:** Try using [Explorer](../functions/explorer/index.md).<br>
You can sort by author name or installation date, among other things, and filter the list by a search term, making it easier to find what you want. If you add frequently used items to Favorite, you can filter the list with "♥ only".<br>
Even when using Explorer, organizing items into folders is helpful because you can sort by folder.

**A3:** If you use what you're looking for frequently, it may appear under "Recently used" in the [right-click menu](../howto/rclick.md).<br>
You can change the maximum number of items remembered under "[Display](../config/disp.md)" in Preferences.

### Q: I want to run a network update for several ghosts at once.

**A1:** You can do this in [Explorer](../functions/explorer/index.md).<br>
To update all ghosts with available updates at once, right-click and select "Smart update with RSS".<br>
To choose which ghosts to update, select multiple ghosts with Ctrl + click or a similar method, then right-click and select "Network update". This option is unavailable if the selection includes a running ghost, so leave running ghosts out of the selection.

### Q: I want to set a common scaling factor for all ghosts and balloons in SSP at once.

**A1:** You can do this in [Ghost (2)](../config/ghost2.md).<br>
Use the "Common shell scaling settings..." and "Common balloon scaling settings..." buttons to set the scaling factors. These apply to all ghosts and balloons that do not have individual scaling settings.

### Q: Where can I find ghosts and balloons? How do I add them?

**A1:** You can find them on search sites such as "GHOST TOWN" and "BALLOON TOWN". See the [links](links.md#各種追加データを探す) for details.<br>
To add a downloaded NAR file, **drop** it onto a running SSP character. The steps are described in "[Adding content](../howto/add.md)".

### Q: I want to delete a ghost or balloon I added.

**A1:** To delete the current ghost, select "Uninstall" from the right-click menu. This option is unavailable for some ghosts. To make it always available, turn on "Always show uninstall menu" under "[General](../config/ippan.md)" in Preferences.

**A2:** In [Explorer](../functions/explorer/index.md), select an item from the list of ghosts, shells, balloons, and so on, **right-click** it, and select "Delete". The files are moved to the Recycle Bin.<br>
You cannot delete items that are in use, such as running ghosts or balloons currently in use.

### Q: Ghosts get in the way when I use full-screen applications such as games.

**A1:** Turn on "Minimize when a full-screen application starts" under "[Display](../config/disp.md)" in Preferences to automatically minimize ghosts when you start such an application.

**A2:** To minimize them yourself, select "Minimize" (Ctrl+I) from the right-click menu. If "Register hotkey" is enabled under "[General](../config/ippan.md)" in Preferences, you can also minimize them with Ctrl+Shift+Enter while using other software.<br>
To restore them, see the next question.

### Q: My ghost disappeared when I minimized it. How do I bring it back?

**A1:** **Double-click** the SSP icon in the notification area (task tray) at the bottom right of the screen.<br>
In Windows 11, the icon may be under "Show hidden icons" (the "^" button).<br>
If "Always show task tray icon" is turned off under "[General](../config/ippan.md)" in Preferences, the icon appears only while SSP is minimized.

### Q: I want to move SSP to another computer.

**A1:** Exit SSP, then copy the entire SSP folder (the installation folder) to the new computer. Run `ssp.exe` in the copied folder to use your ghosts, shells, balloons, and other data, as well as your SSP settings, just as before.<br>
However, file associations, Start menu shortcuts, and the setting to start SSP automatically when the computer starts will not be recreated on the new computer. If needed, configure them again from “[General](../config/ippan.md)” in Preferences or from Explorer (see “[Installation and startup](../howto/boot.md#パソコンの起動と同時に起動する)”).

**A2:** To share only ghost save data between computers, you can use the “[Save data](../config/saveshare.md)” feature with a synced folder such as OneDrive or Dropbox. This feature is under development.

### Q: I want to display SSP menus and other interface elements in English or another language.

**A1:** Select a language from “Language” in the right-click menu. The change takes effect after you restart SSP.<br>
Ghost dialogue will not be translated.

### Q: I want to stop using SSP. How do I remove it?

**A1:** If you enabled “Associate files” during installation, you can remove “SSP” from “Installed apps” in Windows. All data, including ghosts, will also be deleted, so move anything you want to keep to another location first.<br>
See [Installation and startup](../howto/boot.md#アンインストールする) for instructions, including what to do if SSP does not appear in “Installed apps”.

## Questions about problems and suspicious behavior

### Q: How do I report a bug? Who should I report it to, and how?

**A1:** To decide where to report it, read “How to report bugs (for Ukagaka)” in [Links](links.md#その他).<br>
You can report SSP problems through [SSP BUGTRAQ ToDo](ssp.md#todoフィードバック). Report problems with ghosts, shells, balloons, and so on to their respective authors.

### Q: Whenever I run a network update, I get a message saying something called an MD5 check does not match.

**A1:** If you have utilities that affect network connections installed, temporarily disable them.<br>
These include antivirus and firewall software.

**A2:** Try updating your network drivers (special software that operates wireless or wired LAN connections).

**A3:** Contact the ghost's author.<br>
If the ghost tells you the name of the file whose MD5 does not match, passing that along may help.

### Q: My ghost has stopped talking. I checked its ghost-specific menu settings, but nothing seems to be set to stop it from talking.

**A1:** Some ghosts stop talking if they extend beyond the edge of the screen.<br>
Even if the ghost appears to fit on screen, an invisible (transparent) part of its character window may extend beyond the edge. Try moving it farther away from the edge.

### Q: My ghost's expressions and so on become strange (especially when changing ghost-specific modes), or its dialogue is clearly wrong.

**A1:** Check whether [Old specification support](../config/index.md#旧仕様サポート) under “Options” in the right-click menu is ON.

### Q: SSP keeps displaying errors. It seems to work if I continue using it, but what should I do?

**A1:** If you are just using the ghost, ignoring the errors will not cause problems.<br>
The ghost author may appreciate a detailed report of the errors.

**A2:** When you turn on “Enable developer features” for the first time under “[General](../config/ippan.md)” in Preferences, the error notification level changes to “3.Warning”, so even minor errors are reported. If you are not a ghost developer, set “Notify errors at or above level ○○” to “5.Critical” under “[Development/Other](../config/dev.md)” in Preferences.<br>
Turning OFF “Enable developer features” hides the “Development/Other” page, but the notification level stays the same. Restore the notification level before turning it OFF.

### Q: SSP crashes suddenly.

**A1:** If “Use crossfader” is enabled under “[Display](../config/disp.md)” in Preferences, try turning it off. Some users have reported improved stability.

**A2:** Try turning ON “Use exception handler” under “[Development/Other](../config/dev.md)” in Preferences. However, this is not recommended while developing a ghost, because you may not notice problems. This option is only visible when “Enable developer features” is ON under “General” in Preferences.

**A3:** A file named `STACKTRC.TXT` may have been created in the same folder as `ssp.exe`.<br>
If so, please report it to [SSP BUGTRAQ ToDo](ssp.md#todoフィードバック).<br>
The file contains all your environment information, but providing as much detail as possible, such as which ghosts were running and which settings you changed from their defaults, makes the problem easier to fix.<br>
For details, also see the earlier question, “[How do I report a bug?](#q-バグ報告の仕方を教えてください誰にどう報告すればよいですか)”.

**A4:** If SSP crashes frequently, please report it to ToDo even if `STACKTRC.TXT` has not been created.<br>
In that case, too, please provide as much detail as possible about your environment, actions that tend to reproduce the problem, how often it occurs, and so on.

### Q: I get an error when I try to install a ghost, shell, or balloon.

**A1:** Most shells are made for a specific ghost. Drop the shell onto the ghost it was made for while that ghost is displayed. If the shell was not made for that ghost, a message will appear and it cannot be installed. The same applies to additional content made for a specific ghost; the ghost will let you know when you drop it.<br>
For details, see “[Adding content](../howto/add.md#シェルの追加).”

**A2:** The download may have failed, leaving a corrupted file. Please download it again.

**A3:** If “Perform virus check” under “[General](../config/ippan.md)” in Preferences is enabled (on Windows 10 or later), installation or network update will fail immediately if the virus check detects a problem. Check whether the source is trustworthy, including when your antivirus software displays a warning.

### Q: The display looks wrong when screen scaling is enabled (high DPI).

**A1:** Try toggling “High DPI support” under “[Display](../config/disp.md)” in Preferences, then restart SSP.<br>
If you only want to change the size of characters or balloons, see “[I want to set the ghost and balloon scaling rates for all of SSP at once](#q-ssp全体共通のゴーストバルーンの拡大縮小率をいっぺんに設定したいです).”

### Q: Menu or ghost text is garbled on a non-Japanese version of Windows.

**A1:** Under “[Internationalization](../config/i18n.md)” in Preferences, try changing the “Default character encoding” setting for the affected text. Normally, you can leave all settings at Default; SSP will try to detect the encoding automatically.<br>
If the menu or balloon font is the cause, you can select a different font using “Override menu font settings” or “Override balloon font settings” on the same page.

### Q: I cannot use network update or headlines on a network at work, school, or another organization.

**A1:** The network may use a proxy server. Check “Automatically use Windows settings” under “[Connection (1)](../config/conn1.md)” in Preferences. It is enabled by default.<br>
If it is disabled, or if you use a proxy different from the one in Windows settings, enter the type (HTTP, HTTPS, SOCKS4, or SOCKS5), name, and port number under “Use a proxy server” on the same page.

**A2:** “Verify server certificates for SSL/TLS connections” on the same page should normally be enabled. Temporarily disable it for testing only if you have trouble communicating with a server that supports SSL or similar protocols. This reduces connection security, so turn it back on after testing.

### Q: SSP stopped starting after I switched to a very buggy ghost.

**A1:** If SSP terminated abnormally last time, it will start the default ghost instead of the previous ghost on its next launch. First, try starting SSP again.

**A2:** The ghost to launch is specified in `data\profile\app.dat` in the SSP folder.<br>
Deleting the line that starts with `Ghost` will restore the default ghost. Note that deleting `app.dat` itself will reset all SSP settings to their defaults.<br>
You can also achieve the same result by moving the affected ghost out of the `ghost` folder temporarily so SSP cannot find it.

**A3:** Try moving the `profile` folder in that ghost’s `ghost\master` folder to another location. This will reset the settings and state SSP remembers for that ghost to their defaults.<br>
Alternatively, you can install SSP in another location to create a clean installation, then move only folders such as `ghost` and `balloon` to it.

### Q: The Windows confirmation dialog (UAC) says “SSP Helper.” Is that safe?

**A1:** `SSPH.exe` is part of SSP, an auxiliary program that helps SSP perform tasks. The confirmation dialog appears only during “NTP time sync,” which changes your computer’s clock.<br>
For how to verify that it is genuine and what happens when you select “Yes” or “No,” see “[About SSPH (SSP Helper)](ssph.md).”

## Other questions

### Q: What does SSP stand for?

**A1:** It originally stood for Sakura Script Player, but it is now considered not to stand for anything.<br>
Surprisingly, it does not stand for Shima-Shima-Panchu.

### Q: Can I use SSP on a Mac, Linux, or a smartphone?

**A1:** SSP is baseware for Windows. It can also run in the Wine compatibility environment. For details, see “[SSP basics](ssp.md#対応環境情報).”<br>
Other baseware is available for Mac, Linux, and Android, as listed in the “[Links](links.md#ssp以外のベースウェア).” Platform support and compatibility vary by baseware.

### Q: Is SSP free?

**A1:** SSP is freeware and can be used freely. However, the developer is not responsible for any damage resulting from its use. For details, see “[SSP basics](ssp.md#著作権免責表示).”<br>
Ghosts, shells, balloons, and other content each have terms of use set by their authors. You can read a ghost’s terms of use from “Information”→“Terms of this ghost” in the right-click menu ([Information menu](information.md#キャラクタの利用条件)).

### Q: I want to try creating my own ghosts, shells, or balloons.

**A1:** See the [Developer help](../dev/index.md), as well as the [Links](../dev/links.md) and [FAQ](../dev/faq.md) pages it points to. This help alone won't teach you much about how to create them, but it brings together SSP's developer features and starting points for further research.

### Q: I want to talk to someone about ghosts!

**A1:** You might find people on the "Kairanban" listed in the [Links](links.md#コミュニティなど), or under tags such as "#ukagaka" and "#伺か" on X and Mastodon.
