# Frequently asked questions

This page covers frequently asked questions about SSP using information known at the time this help was written.<br>
Please check here before asking a question.

- [Questions about usage](#操作方法などの質問)
- [Questions about bugs and suspicious behavior](#不具合あやしい動作についての質問)
- [Other questions](#その他の質問)

## Questions about usage

### Q: A balloon or shell has moved off-screen, and I can't get it back.

**A1:** You can restore it using the “Reset shell position” or “Reset balloon position” [keyboard shortcut](../functions/shortcut.md).<br>
You can also access these functions from the [Utilities menu](../functions/index.md) in the right-click menu. If the shell is off-screen, you can open the menu by right-clicking the ghost's icon in the system tray.<br>
However, this method won't work if the position was already incorrect when the ghost was first launched.<br>
In that case, contact the ghost's author.

### Q: I have so many ghosts and balloons that it's hard to find them in the menu. Is there an easier way?

**A1:** Have you tried [organizing them into folders](../config/folder.md)?<br>
When you use folders, the menu is also divided into submenus for each folder, making items easier to find.<br>
![Example of a ghost menu organized into folders](../assets/screenshots/config/folder/3.png)

**A2:** Use [Explorer](../functions/explorer/index.md).<br>
You can sort by author name or installation date and filter the list by entering a search term, making it easier to find what you want. If you register frequently used items as favorites, you can filter them with “♥ only”.<br>
Folders are also useful in Explorer: if you have organized items into folders, you can sort by folder.

**A3:** If you use the item frequently, it may be listed under “Recently used” in the [right-click menu](../howto/rclick.md).<br>
You can change the maximum number of items remembered under “[Display](../config/disp.md)” in Preferences.

### Q: I want to run network updates for multiple ghosts at once.

**A1:** You can do this in [Explorer](../functions/explorer/index.md).<br>
To update all ghosts with available updates, right-click and select “Smart update with RSS”.<br>
To choose which ghosts to update, select multiple ghosts using Ctrl + click or a similar method, then right-click and select “Network update”. This option is unavailable if a running ghost is selected, so exclude any running ghosts from your selection.

### Q: I want to set a common scaling factor for ghosts and balloons across SSP all at once.

**A1:** You can do this under [Ghost (2)](../config/ghost2.md).<br>
Press the common scaling settings button and configure the scaling factor. When you close the settings screen, it will apply to all ghosts that do not have an individual scaling factor set.

## Questions about bugs and suspicious behavior

### Q: How do I report a bug? Who should I report it to, and how?

**A1:** Read “How to report a bug (for Ukagaka)” in the [links](links.md#その他).

### Q: Whenever I run a network update, it says something about an MD5 check not matching.

**A1:** If you have any utilities that modify network traffic, temporarily disable them.<br>
Examples include antivirus and firewall software.

**A2:** Try updating your network drivers (special software that operates wireless or wired LAN connections).

**A3:** Contact the ghost's author.<br>
If the ghost reports the name of the file with the MD5 mismatch, passing that information along may help.

### Q: My ghost has stopped talking. I checked its own menu settings, but it doesn't appear to be set to stay silent.

**A1:** Some ghosts may stop talking if they extend beyond the edge of the screen.<br>
Even if the ghost doesn't appear to extend off-screen, an invisible (transparent) part of its character window might, so try moving it farther from the edge.

### Q: My ghost's expressions or other visuals look wrong, especially when changing ghost-specific modes, or it says things that are clearly wrong.

**A1:** Check whether [Settings: Legacy specification support](../config/index.md) is ON.

### Q: SSP keeps showing errors. It seems to keep working if I continue using it, but what should I do?

**A1:** If you are just using the ghost, you can safely ignore the errors; they won't cause problems.<br>
The ghost's author may appreciate a detailed report of the errors.

### Q: SSP suddenly crashes.

**A1:** Some users report that turning off the [crossfade feature](../config/disp.md) makes SSP more stable.

**A2:** Try turning on [Use exception handler](../config/dev.md). However, this is not recommended when developing a ghost, because it can hide problems.

**A3:** A file named STACKTRC.TXT may have been created in the same folder as ssp.exe.<br>
If so, please submit a report to the [SSP BUGTRAQ ToDo](ssp.md).<br>
The file contains all the environment information, but providing as much detail as possible, such as which ghosts were running and any settings changed from their defaults, makes it easier to fix the problem.<br>
For more information, also see the earlier question, “[How do I report a bug?](#q-バグ報告の仕方を教えてください誰にどう報告すればよいですか)”

**A3:** Even if STACKTRC.TXT was not created, please report frequent crashes to the ToDo.<br>
In that case, please provide as much detail as possible about your environment, actions that make the problem easy to reproduce, how often it occurs, and so on.

### Q: SSP stopped starting after I switched to a very buggy ghost.

**A1:** The settings file is located at data → profile → app.dat inside the folder containing ssp.exe.<br>
Delete this file, or delete the relevant lines inside it (lines beginning with something like Ghost), to return to the default ghost.<br>
You can also achieve the same result by moving the affected ghost out of the ghost folder temporarily so that SSP cannot find it.<br>
SSP also includes a feature that automatically performs these steps if it stops during startup.

**A2:** Try deleting realize.txt in data → profile inside the folder containing ssp.exe, as well as the profile folder created inside each ghost.<br>
Alternatively, you can extract SSP to a different location for a clean installation, then move only the ghost and balloon folders and similar data to it.

## Other questions

### Q: What does SSP stand for?

**A1:** It originally stood for Sakura Script Player, but it is now considered not to stand for anything.<br>
Surprisingly, it does not stand for Shima-Shima-Panchu.

### Q: I want to talk to someone about ghosts!

**A1:** You may find people on the “Bulletin Board” listed in the [links](links.md), or on Twitter.
