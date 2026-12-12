# Frequently asked questions

Here are answers to common questions about SSP, based on information available when this help was written.<br>
Please check them before asking a question.

- [Questions about usage](#操作方法などの質問)
- [Questions about problems and unusual behavior](#不具合あやしい動作についての質問)
- [Other questions](#その他の質問)

## Questions about usage

### Q: A balloon or shell has gone off-screen, and I can't bring it back.

**A1:** You can bring it back using the “Reset shell position” or “Reset balloon position” [keyboard shortcut](../functions/shortcut.md).<br>
You can also use these functions from the [Functions menu](../functions/index.md) in the right-click menu. Even if the shell is off-screen, you can open the menu by right-clicking the ghost's icon in the system tray.<br>
However, this method cannot be used if the position is already incorrect when the ghost is first launched.<br>
In that case, contact the ghost's author.

### Q: I have so many ghosts (or balloons) that it's hard to find them in the menu. What can I do?

**A1:** Have you tried [organizing them into folders](../config/folder.md)?<br>
This also divides the menu into submenus for each folder, making things easier to find.<br>
![Example of a ghost menu organized by folder](../assets/screenshots/config/folder/3.png)

**A2:** Try using [Explorer](../functions/explorer/index.md).<br>
You can sort the list by author name or installation date, among other options, and filter it using a search term, making it easier to find what you want. If you register frequently used items as Favorites, you can filter the list using “♥ only”.<br>
Folders are also useful in Explorer, since you can sort by folder.

**A3:** If you use what you're looking for frequently, it may be under “Recently used” in the [right-click menu](../howto/rclick.md).<br>
You can change the maximum number of items remembered under “[Display](../config/disp.md)” in Preferences.

### Q: I want to run network updates for multiple ghosts at once.

**A1:** You can do this in [Explorer](../functions/explorer/index.md).<br>
To update all ghosts with available updates at once, right-click and select “Smart update with RSS”.<br>
To choose which ghosts to update, select multiple ghosts using Ctrl + click or a similar method, then right-click and select “network update”. This option is unavailable if a running ghost is selected, so deselect any running ghosts first.

### Q: I want to set a common scaling rate for ghosts and balloons across SSP at once.

**A1:** You can do this under [Ghost (2)](../config/ghost2.md).<br>
Click the common scaling settings button and configure the settings. When you close the settings window, they will apply to all ghosts that do not have individual scaling rates set.

## Questions about problems and unusual behavior

### Q: How do I report a bug? Who should I report it to, and how?

**A1:** Please read “How to report bugs (in Ukagaka)” in the [links](links.md#その他).

### Q: Whenever I run a network update, it says something doesn't match at the MD5 check.

**A1:** If you have utilities that modify network traffic installed, temporarily disable them.<br>
These include antivirus and firewall software.

**A2:** Try updating your network drivers (special software that enables wireless or wired LAN connections).

**A3:** Contact the ghost's author.<br>
If the ghost reports the name of the file with the md5 mismatch, including that information may help.

### Q: My ghost has stopped talking. I checked its ghost-specific menu settings, but it doesn't appear to be set to stay silent.

**A1:** Some ghosts stop talking if they extend beyond the edge of the screen.<br>
Even if the ghost doesn't appear to be off-screen, an invisible (transparent) part of its character window may extend beyond the edge, so try positioning it with some room to spare.

### Q: My ghost's expressions become strange (especially when changing ghost-specific modes), or it says things that are clearly wrong.

**A1:** Check whether [Settings: Legacy specification support](../config/index.md) is turned ON.

### Q: SSP keeps displaying errors. It seems to work if I continue using it, but what should I do?

**A1:** If you're just using SSP, you can safely ignore them; they should not cause problems.<br>
The ghost's author may appreciate a detailed report of the errors.

### Q: SSP crashes suddenly.

**A1:** Some users have reported improved stability after turning off the [crossfade function](../config/disp.md).

**A2:** Try turning on [Use exception handler](../config/dev.md). However, this is not recommended while developing a ghost, because it can hide errors.

**A3:** A file named STACKTRC.TXT may have been created in the same folder as ssp.exe.<br>
If so, please report it to [SSP BUGTRAQ's ToDo](ssp.md).<br>
Although the file contains all the environment information, including as much detail as possible, such as which ghosts were running and what settings you changed from their defaults, makes the problem easier to fix.<br>
For details, also see the earlier question “[How do I report a bug?](#q-バグ報告の仕方を教えてください誰にどう報告すればよいですか)”.

**A3:** Even if STACKTRC.TXT was not created, please report frequent crashes to ToDo.<br>
In that case, too, include as much detail as possible about your environment, actions that make the problem easy to reproduce, and how often it occurs.

### Q: SSP stopped starting after I switched to a very buggy ghost.

**A1:** The configuration file is data → profile → app.dat, relative to the folder containing ssp.exe.<br>
Delete it, or delete the relevant lines inside it (lines beginning with “Ghost” followed by something else), to return to the default ghost.<br>
You can also do the same by moving the affected ghost out of the ghost folder so that SSP cannot find it.<br>
SSP also includes a function that automatically performs these operations if it stops during startup.

**A2:** Try deleting realize.txt in data → profile, relative to the folder containing ssp.exe, as well as the profile folder created inside each ghost.<br>
Alternatively, you can extract SSP to another location for a clean installation, then move only the ghost and balloon folders and similar content to it.

## Other questions

### Q: What does SSP stand for?

**A1:** It originally stood for Sakura Script Player, but it is now considered not to stand for anything.<br>
It may surprise you, but it does not stand for Shima-Shima-Panchu.

### Q: I want to talk about ghosts with someone!

**A1:** You may find people on the “Bulletin board” in the [links](links.md), or on Twitter.
