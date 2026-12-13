# Frequently Asked Questions

This page provides answers to common questions about SSP, based on information available when this help was written.<br>
Please check here before asking a question.

- [Questions about using SSP](#操作方法などの質問)
- [Questions about problems and unusual behavior](#不具合あやしい動作についての質問)
- [Other questions](#その他の質問)

## Questions about using SSP

### Q: A balloon or shell has moved off-screen, and I can't get it back.

**A1:** You can restore it using the [keyboard shortcuts](../functions/shortcut.md) for “Reset shell position” (Ctrl - Shift - F12) and “Reset balloon position” (Ctrl - Shift - F10).<br>
You can also run these commands from the [Utilities menu](../functions/index.md) in the right-click menu. If the shell is off-screen, **right-click** the ghost's icon in the system tray to open the same menu.<br>
However, this method will not work if the ghost's position is incorrect when it is first launched. In that case, contact the ghost's author.

### Q: I have so many ghosts and balloons that it's hard to find them in the menu. Is there a better way?

**A1:** Have you tried [organizing them into folders](../config/folder.md)?<br>
When you organize them into folders, the menu is also divided into submenus for each folder, which should make things easier to find.<br>
![Example of a ghost menu organized by folder](../assets/screenshots/config/folder/3.png)

**A2:** Try using [Explorer](../functions/explorer/index.md).<br>
You can sort the list by author name, installation date, and more, or filter it by entering a search term. This should make it easy to find what you're looking for. If you register frequently used items as Favorites, you can filter the list using “♥ only”.<br>
Even when using Explorer, organizing items into folders is useful because you can sort by folder.

**A3:** If you use the item frequently, it may be listed under “Recently used” in the [right-click menu](../howto/rclick.md).<br>
You can change the maximum number of items remembered under “[Display](../config/disp.md)” in Preferences.

### Q: I want to run a network update for multiple ghosts at once.

**A1:** You can do this in [Explorer](../functions/explorer/index.md).<br>
To update all ghosts with available updates, right-click and select “Smart update with RSS”.<br>
To choose which ghosts to update, select multiple ghosts using Ctrl + click or similar, then right-click and select “Network update”. You cannot select this option if any of the selected ghosts are running, so exclude them from your selection.

### Q: I want to set the default scaling for all ghosts and balloons in SSP at once.

**A1:** You can do this under [Ghost (2)](../config/ghost2.md).<br>
Set the scale using the “Common shell scale settings...” and “Common balloon scale settings...” buttons. The settings apply to all ghosts and balloons that do not have individual scaling settings.

### Q: I want to stop using SSP. How do I remove it?

**A1:** If you enabled “Associate files” during installation, you can remove “SSP” from “Installed apps” in Windows. All data, including ghosts, will also be deleted, so first move anything you want to keep to another location.<br>
For instructions, including what to do if SSP does not appear under “Installed apps”, see [Installation and startup](../howto/boot.md#アンインストールする).

## Questions about problems and unusual behavior

### Q: How do I report a bug? Who should I report it to, and how?

**A1:** To decide where to report it, please read “How to report bugs (in Ukagaka)” in the [links collection](links.md#その他).<br>
You can report SSP problems through the [SSP BUGTRAQ ToDo](ssp.md#todoフィードバック). Report problems with ghosts, shells, balloons, and so on to their respective authors.

### Q: Whenever I run a network update, it says something called an MD5 check doesn't match.

**A1:** If you have utilities that modify network behavior installed, temporarily disable them.<br>
These include antivirus software and firewall software.

**A2:** Try updating your network drivers (special software that enables wireless or wired LAN connections).

**A3:** Contact the ghost's author.<br>
If the ghost reported the name of the file with the MD5 mismatch, it may help to include that information.

### Q: My ghost has stopped talking. I checked its own menu settings, and it doesn't seem to be set not to talk.

**A1:** Some ghosts stop talking if they extend beyond the edge of the screen.<br>
Even if the ghost appears to be entirely on-screen, an invisible (transparent) part of the character window may extend beyond the edge. Try placing it a little farther from the edge.

### Q: My ghost's expressions look wrong, especially when changing ghost-specific modes, or it says things that are clearly incorrect.

**A1:** Check whether [Old specification support](../config/index.md#旧仕様サポート) is ON under “Options” in the right-click menu.

### Q: SSP keeps showing errors. It seems to work if I continue using it, but what should I do?

**A1:** If you're just using the ghost, ignoring the errors will not cause problems.<br>
The ghost's author may appreciate a detailed report of the errors.

**A2:** When you turn ON “Enable developer features” for the first time under “[General](../config/ippan.md)” in Preferences, the error notification level changes to “3.Warning”, and even minor errors are reported. If you are not a ghost developer, set “Notify errors of level ○○ or higher” to “5.Critical” under “[Development/Other](../config/dev.md)” in Preferences.<br>
Turning OFF “Enable developer features” hides the “Development/Other” page, but leaves the notification level unchanged. Reset the notification level before turning it OFF.

### Q: SSP crashes suddenly.

**A1:** If “Use crossfader” is enabled under “[Display](../config/disp.md)” in Preferences, some users have reported improved stability after turning it off.

**A2:** Try turning ON “Use exception handler” under “[Development/Other](../config/dev.md)” in Preferences. However, this is not recommended while developing a ghost, because it can hide problems. This option is only shown when “Enable developer features” is ON under “General” in Preferences.

**A3:** A file named `STACKTRC.TXT` may have been created in the folder containing `ssp.exe`.<br>
If so, please report the problem to the [SSP BUGTRAQ ToDo](ssp.md#todoフィードバック).<br>
The file contains all the environment information, but providing as much detail as possible, such as which ghosts were running and what settings you changed from their defaults, makes it easier to fix the problem.<br>
For details, also see the earlier question, “[How do I report a bug?](#q-バグ報告の仕方を教えてください誰にどう報告すればよいですか)”

**A4:** Even if `STACKTRC.TXT` was not created, please report frequent crashes to ToDo.<br>
In that case, too, provide as much detail as possible about your environment, the actions that make the problem easy to reproduce, how often it occurs, and so on.

### Q: SSP stopped starting after I switched to a very buggy ghost.

**A1:** If SSP terminated abnormally the previous time, it will start the default ghost instead of the previous ghost on its next launch. First, try starting SSP again.

**A2:** The ghost to start is specified in `data\profile\app.dat` in the SSP folder.<br>
Delete the line beginning with `Ghost` to return to the default ghost. Note that deleting `app.dat` itself resets all SSP settings to their defaults.<br>
You can also achieve the same result by moving the affected ghost out of the `ghost` folder temporarily, so SSP cannot find it.

**A3:** Try moving the `profile` folder in that ghost's `ghost\master` folder to another location. This resets the settings and state SSP remembers for that ghost to their defaults.<br>
Alternatively, you can install SSP in another location for a clean installation, then move only the `ghost` and `balloon` folders and similar folders to it.

### Q: The Windows confirmation screen (UAC) showed “SSP Helper”. Is that OK?

**A1:** `SSPH.exe` is part of SSP, an auxiliary program that helps SSP perform tasks. The confirmation screen appears only for “NTP time sync”, which changes the computer's clock.<br>
For how to verify that it is genuine and what happens when you select “Yes” or “No”, see “[About SSPH (SSP Helper)](ssph.md)”.

## Other questions

### Q: What does SSP stand for?

**A1:** It originally stood for Sakura Script Player, but it is now considered not to stand for anything.<br>
Surprisingly, it does not stand for Shima-Shima-Panchu.

### Q: I want to talk to someone about ghosts!

**A1:** You may find people on the “Kairanban” listed in the [links collection](links.md#コミュニティなど), or under the “#ukagaka” and “#伺か” tags on X or Mastodon.
