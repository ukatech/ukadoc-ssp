# About SSPH (SSP Helper)

If you've seen the unfamiliar `SSPH.exe` in your SSP folder or on a Windows screen and are concerned, this page is for you.<br>
The `data\SSPH.exe` file in your SSP installation folder is SSPH, a helper program that assists SSP. It is part of SSP and comes with the main SSP program (`ssp.exe`). Its name is short for **SSP Helper**.

SSPH starts only when requested by the main SSP program or another component, and exits as soon as its task is complete. It does not normally run in the background.<br>
If you were unsure why “SSP Helper” or “SSPH.exe” appeared in a Windows User Account Control (UAC) prompt, see “[When a UAC prompt appears](#uacの確認画面が出るとき)”.

## What is SSPH?

- **File location**<br>
  It is located at `(SSPのフォルダ)\data\SSPH.exe`.
- **File properties**<br>
  On the “Details” tab, the file description is “SSP Helper”, the product name is “SSPH”, and the company name is “SSP BUGTRAQ”.
- **How it starts**<br>
  The main SSP program, the installer, or the removal operation in Windows “Installed apps” starts it with a specified task. You do not need to start it yourself. If started without arguments, it exits without doing anything.
- **What it displays**<br>
  Depending on the task, it displays an installation screen, a progress window, or a confirmation message. Otherwise, it displays nothing.
- **Network communication**<br>
  SSPH itself communicates over the network only when you choose to download a language pack in the installer. It downloads the pack from its distribution site (GitHub).

## What SSPH does

| Situation | SSPH's task | UAC prompt caused by SSPH |
|---|---|---|
| NTP time sync | Sets the computer's clock to the server's time | May appear |
| Installing SSP | Displays the installation screen and copies SSP files to the installation location | Does not appear |
| Updating SSP | Waits for SSP to exit, overwrites files with the downloaded update, and restarts SSP | Does not appear |
| Getting a ghost's update location | Checks the ghost's update location (`homeurl`) | Does not appear |
| Uninstalling SSP | Removes the SSP folder and registration information | Does not appear |

SSPH.exe itself is configured not to request administrator privileges (`asInvoker`). “May appear” in the table means that, only for NTP time sync, the main SSP program asks Windows to start SSPH with administrator privileges.

## When a UAC prompt appears

Changing the computer's clock requires Windows administrator privileges. SSPH appears in a UAC prompt asking whether to allow changes to your device only during NTP time sync.

### When it appears

- When the ghost corrects the clock through “Utilities→NTP time sync” in the right-click menu. The prompt does not appear just by selecting the menu item. It appears after the server has been queried, when the ghost actually starts correcting the clock.
- When a ghost starts NTP time sync on its own. A ghost can query a time server using the Sakura Script command `\![executesntp]`. If it connects, the `OnSNTPCompare` event is sent, and the ghost can correct the clock by including `\6` in its script. This is why a prompt may appear while a ghost is talking, even if you did not select the menu item.
- When “Automatically synchronize clock” is enabled in Preferences. The clock is corrected at the specified intervals, and a prompt may appear each time. You cannot select this setting when running SSP normally under an administrator account with UAC enabled (see “When it does not appear” below).

### Understanding the prompt

The prompt shows “SSP Helper” or “SSPH.exe” as the program name. Because SSPH.exe is not digitally signed, its publisher is shown as “Unknown”. The exact appearance varies by Windows version.

An “Unknown” publisher alone does not tell you whether the file is genuine. Select “Show more details” on the prompt and check the following:

- The program location is `data\SSPH.exe` in your SSP folder.
- The arguments start with `time` (the instruction for NTP time sync).

How the details are displayed also varies by Windows version. If you do not recognize the file shown, select “No”.

### If you select “Yes” or “No”

- **Yes**<br>
  SSPH sets the computer's clock to the time obtained from the server and exits. It also accounts for the time elapsed while the prompt was open. SSPH does nothing other than change the clock.
- **No**<br>
  The clock is not changed. This does not affect SSP's other functions.<br>
  However, the ghost is notified that the clock was corrected (the `OnSNTPCorrect` event). As a result, the ghost may talk as if it corrected the clock, even though the clock has not actually changed.

### When it does not appear

- When SSP is running as administrator. The main SSP program changes the clock itself, so SSPH is not used and no prompt appears.
- When SSP is running normally under an administrator account with UAC enabled. “Automatically synchronize clock” is grayed out and cannot be selected, so the prompt will not appear automatically. However, a prompt will appear for NTP time sync started from the menu or by a ghost, as described above.
- When you are a standard user without administrator privileges. You can select “Automatically synchronize clock”. A prompt asking for an administrator's password may appear each time the clock is corrected.

### If you do not want to see a confirmation prompt

- Do not use NTP time sync. Recent versions of Windows set the clock automatically.
- We recommend leaving “Automatically sync the clock” off. However, even when it is off, a confirmation prompt may appear when a ghost performs NTP time sync.
- We do not recommend running SSP as administrator solely to avoid confirmation prompts. Doing so would run SSP and all ghosts running in it with administrator privileges.

!!! tip "ヒント"

    SSPH does not cause UAC confirmation prompts during operations other than those described here (installation, SSP updates, retrieval of a ghost's update URL, and uninstallation).<br>
    If a confirmation prompt appears during one of these operations, select “Show details” to check the file that is about to run. If you do not recognize the file, select “No”.

## How each operation works

### Installing SSP

When you run the SSP installer (a self-extracting exe), `data\SSPH.exe` among the extracted files displays the installation screen. The “Do you want to install SSP?” confirmation that appears immediately after you launch the installer comes from the self-extracting component, not SSPH.

- **Installation location**<br>
  If an SSP installation is registered for file associations, its folder is entered by default. Otherwise, the default is `%LOCALAPPDATA%\Programs\SSP`.
- **Available options**<br>
  The options are a Start menu shortcut, file associations, a desktop shortcut, and language pack downloads. By default, the Start menu shortcut and file associations are on, and the desktop shortcut is off. The language pack option is on if a pack is available for your language.
- **UAC-protected folders**<br>
  Folders under `Program Files` or `Windows` cannot be selected as the installation location because writing to them requires administrator privileges. Select another folder (for example, `C:\Users\ユーザー名\SSP`).
- **Folders containing non-SSP files**<br>
  If you select a folder that already contains files but does not contain `ssp.exe` and `data\SSPH.exe`, a confirmation prompt appears. This is because all data in the folder will be deleted when you uninstall SSP.

When installation is complete, SSP starts.

### Updating SSP

SSP updates are applied either immediately after download or the next time SSP starts if an update was downloaded and deferred. SSP copies `data\SSPH.exe` as `data\SSPH2.exe`, launches it, and then exits. Since SSP's files cannot be overwritten while SSP is running, `SSPH2.exe` waits for SSP to exit before starting.

`SSPH2.exe` displays an “Updating SSP...” window and extracts the downloaded update, overwriting existing files. It then deletes the downloaded files and restarts SSP, and the restarted SSP deletes `SSPH2.exe`.

For update instructions, see [Updating SSP](../howto/verup.md).

### Retrieving a ghost's update URL

When SSP needs to know a ghost's update URL (`homeurl`), it may ask SSPH to look it up. SSPH does so as follows:

1. It reads dictionary files and other files in the ghost's `ghost\master` folder and looks for a `homeurl` entry.
2. If it cannot find one, it temporarily loads the ghost's SHIORI and retrieves the `homeurl` resource.

This runs in a separate process from SSP, which waits for up to 2 minutes. Any dialogs that open during this time are closed automatically.<br>
While SSPH is running, SSP temporarily renames executable files in the ghost's folder (except those starting with `perl`, `php`, or `lisp`; for example, `xxx.exe` becomes `xxx_exe`). These executables cannot be launched during this time. Their original names are restored when SSPH finishes.

### Uninstalling SSP

When file associations are enabled, “SSP” is registered in Windows under “Installed apps” (“Programs and Features”). If you remove it from there, SSPH performs the uninstallation.

1. If SSP is running, SSPH asks you to close it first and exits without making any changes.
2. It displays a confirmation prompt stating that all data, including ghosts, will be deleted. Select “Yes” to continue.
3. Since SSPH cannot delete itself from the SSP folder, it creates a copy of itself in the temporary folder (`%TEMP%\SSPHUninstall.exe`) and launches it.
4. The copy removes registrations such as shortcuts and file associations, and deletes everything in the SSP folder (a progress window is displayed).
5. Finally, it displays a completion message.

If the SSP folder is directly under a drive root (such as `C:\`), nothing is deleted, to avoid deleting the contents of the drive.<br>
Everything in the SSP folder, including ghost data and backups, is deleted. Move anything you want to keep to another location beforehand.

`SSPHUninstall.exe` is scheduled for deletion when Windows restarts. If it cannot be scheduled for deletion, it may remain in the temporary folder. If it does, you can delete it.

## How to check if it is genuine

Only these three SSPH file names are associated with SSP:

- `SSPH.exe`: Located in the `data` folder inside the SSP folder. While the installer is running, the copy in the `data` folder of the extracted temporary folder runs.
- `SSPH2.exe`: Created in the same `data` folder only while SSP itself is being updated.
- `SSPHUninstall.exe`: Created in the Windows temporary folder during uninstallation.

An SSPH file with any other name or location may not belong to SSP. Also, the properties display can be altered, so check the location first.<br>
If you are unsure, compare your file with `data\SSPH.exe` from a copy of SSP obtained from [SSP BUGTRAQ](ssp.md#ssp-bugtraq).
