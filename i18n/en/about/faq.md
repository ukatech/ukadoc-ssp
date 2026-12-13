# Frequently Asked Questions

This page provides known answers to common questions about SSP, based on the information available when this help was written.<br>
Please check here before asking a question.

- [Questions about using SSP](#操作方法などの質問)
- [Questions about problems and unusual behavior](#不具合あやしい動作についての質問)
- [Other questions](#その他の質問)

## Questions about using SSP

### Q: My balloon or shell has gone off-screen, and I can't bring it back.

**A1:** You can use the [keyboard shortcuts](../functions/shortcut.md) for "Reset shell position" (Ctrl - Shift - F12) and "Reset balloon position" (Ctrl - Shift - F10) to bring them back.<br>
You can also run these commands from the [Utilities menu](../functions/index.md) in the right-click menu. If the shell is off-screen, **right-click** the ghost's icon in the system tray to open the same menu.<br>
However, this method won't work if the ghost's position was already incorrect when it was first launched. In that case, contact the ghost's author.

### Q: I have so many ghosts (or balloons) that it's hard to find them in the menu. Is there an easier way?

**A1:** Have you tried [organizing them into folders](../config/folder.md)?<br>
When you use folders, the menu is also divided into submenus for each folder, making things easier to find.<br>
![Example of a ghost menu organized by folder](../assets/screenshots/config/folder/3.png)

**A2:** Try using [Explorer](../functions/explorer/index.md).<br>
You can sort items by author, installation date, and more, or filter the list using a search term, making it easier to find what you need. If you register frequently used items as Favorites, you can filter them with "♥ only".<br>
Organizing items into folders is also useful in Explorer, since you can sort by folder.

**A3:** If you use the item frequently, it may appear under "Recently used" in the [right-click menu](../howto/rclick.md).<br>
You can change the maximum number of items remembered under "[Display](../config/disp.md)" in Preferences.

### Q: I want to run a network update for multiple ghosts at once.

**A1:** You can do this in [Explorer](../functions/explorer/index.md).<br>
To update all ghosts with available updates at once, right-click and select "Smart update with RSS".<br>
To choose which ghosts to update, select multiple ghosts using Ctrl + click or a similar method, then right-click and select "Network update". This option is unavailable if your selection includes a running ghost, so exclude any running ghosts.

### Q: I want to set the default scaling for all ghosts and balloons in SSP at once.

**A1:** You can do this under [Ghost (2)](../config/ghost2.md).<br>
Use the "Common shell scale setting..." and "Common balloon scale setting..." buttons to set the scale. It will apply to all ghosts and balloons that do not have individual scaling settings.

### Q: I want to stop using SSP. How do I remove it?

**A1:** If you enabled "Associate files" during installation, you can remove "SSP" from Windows' "Installed apps". This also deletes all data, including ghosts, so move anything you want to keep to another location first.<br>
For instructions, including what to do if SSP does not appear in "Installed apps", see [Installation and startup](../howto/boot.md#アンインストールする).

## Questions about problems and unusual behavior

### Q: How do I report a bug? Who should I report it to, and how?

**A1:** To decide where to report it, read "How to report bugs (for Ukagaka)" in the [links](links.md#その他).<br>
You can report SSP problems through [SSP BUGTRAQ's ToDo](ssp.md#todoフィードバック). Report problems with ghosts, shells, balloons, and similar items to their respective authors.

### Q: Whenever I run a network update, it says something about an MD5 check not matching.

**A1:** If you have utilities that affect network connections installed, temporarily disable them.<br>
Examples include antivirus and firewall software.

**A2:** Try updating your network drivers (the special software used to operate wireless or wired LAN connections).

**A3:** Contact the ghost's author.<br>
If the ghost tells you the name of the file whose MD5 does not match, including it in your report may help.

### Q: My ghost has stopped talking. I've checked its own menu settings, and nothing seems to be set to stop it from talking.

**A1:** Some ghosts stop talking if they extend beyond the edge of the screen.<br>
Even if the ghost appears to be entirely on-screen, an invisible (transparent) part of its character window may extend beyond the edge. Try moving it further away from the edge.

### Q: My ghost's expressions or other features behave strangely (especially when changing a ghost-specific mode), or its talk is clearly wrong.

**A1:** Check whether [Old specification support](../config/index.md#旧仕様サポート) under "Options" in the right-click menu is ON.

### Q: SSP keeps displaying errors. It seems to work if I keep using it, but what should I do?

**A1:** If you are just using the ghost, ignoring the errors will not cause problems.<br>
The ghost's author may appreciate a detailed report of the errors.

**A2:** If "Enable developer features" is ON under "[General](../config/ippan.md)" in Preferences, even minor errors will be reported. If you are not a ghost developer, turn it OFF.<br>
You can select the level of errors to report using "Notify errors at or above the specified level" under "[Development/Other](../config/dev.md)" in Preferences.

### Q: SSP crashes suddenly.

**A1:** If "Use crossfader" is enabled under "[Display](../config/disp.md)" in Preferences, turning it off has been reported to improve stability.

**A2:** Try turning ON "Use exception handler" under "[Development/Other](../config/dev.md)" in Preferences. However, this is not recommended while developing a ghost, because it can hide problems. This option only appears when "Enable developer features" is ON under "General" in Preferences.

**A3:** A file named `STACKTRC.TXT` may have been created in the same folder as `ssp.exe`.<br>
If so, please report the problem to [SSP BUGTRAQ's ToDo](ssp.md#todoフィードバック).<br>
The file contains all your environment information, but details such as which ghosts were running and which settings you changed from their defaults will make the problem easier to fix.<br>
For more information, see the earlier question, "[How do I report a bug?](#q-バグ報告の仕方を教えてください誰にどう報告すればよいですか)".

**A4:** Even if `STACKTRC.TXT` was not created, please report frequent crashes to ToDo.<br>
Please provide as much detail as possible about your environment, actions that make the problem easy to reproduce, how often it occurs, and so on.

### Q: SSP stopped starting after I switched to a very buggy ghost.

**A1:** If SSP did not shut down normally last time, it will launch the default ghost instead of the previous ghost on the next startup. First, try starting SSP again.

**A2:** The ghost to launch is specified in `data\profile\app.dat` in the SSP folder.<br>
Deleting the lines beginning with `Ghost` will restore the default ghost. Note that deleting `app.dat` itself will reset all SSP settings to their defaults.<br>
You can achieve the same result by moving the affected ghost out of the `ghost` folder so that SSP cannot find it.

**A3:** Try moving the `profile` folder in that ghost's `ghost\master` folder to another location. This resets the settings and state SSP remembers for that ghost.<br>
Alternatively, you can install SSP in another location for a clean setup, then move only folders such as `ghost` and `balloon` to it.

### Q: The Windows confirmation screen (UAC) says "SSP Helper". Is that safe?

**A1:** `SSPH.exe` is part of SSP, an auxiliary program that helps SSP perform tasks. The confirmation screen appears primarily during "NTP time sync", which adjusts your computer's clock.<br>
For how to check whether it is genuine and what happens when you select "Yes" or "No", see "[About SSPH (SSP Helper)](ssph.md)".

## Other questions

### Q: What does SSP stand for?

**A1:** It originally stood for Sakura Script Player, but it is now considered not to stand for anything.<br>
Surprisingly, it does not stand for Shima-Shima-Panchu.

### Q: I want to talk to someone about ghosts!

**A1:** You may find people on the "Kairanban" message board listed in the [links](links.md#コミュニティなど), or under tags such as "#ukagaka" and "#伺か" on X or Mastodon.
