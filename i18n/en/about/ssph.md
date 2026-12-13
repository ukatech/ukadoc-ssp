# About SSPH (SSP Helper)

If you have noticed an unfamiliar `SSPH.exe` in the SSP folder or on a Windows screen and are concerned, this page is for you.<br>
The `data\SSPH.exe` file in the folder where SSP is installed is an auxiliary program called SSPH that helps SSP with its tasks. It is part of SSP and comes with the main SSP program (`ssp.exe`). Its name is short for **SSP Helper**.

SSPH starts only when requested by the main SSP program or another component, and exits as soon as its task is complete. It does not normally run in the background.<br>
If you were surprised to see “SSP Helper” or “SSPH.exe” in a Windows User Account Control (UAC) prompt, see “[When a UAC prompt appears](#uacの確認画面が出るとき)”.

## What is SSPH?

- **File location**<br>
  `(SSPのフォルダ)\data\SSPH.exe`.
- **File properties**<br>
  On the “Details” tab, the file description is “SSP Helper”, the product name is “SSPH”, and the company name is “SSP BUGTRAQ”.
- **How it starts**<br>
  The main SSP program, the installer, or the removal operation from Windows “Installed apps” starts it with a specified task. You do not need to start it yourself. If started without arguments, it exits without doing anything.
- **What it displays**<br>
  Depending on the task, it displays an installation screen, a progress window, or a confirmation message. Otherwise, it displays nothing.
- **Network communication**<br>
  SSPH itself communicates over the network only when you choose to download a language pack in the installer. It downloads the pack from its distribution site (GitHub).

## What SSPH does

| Situation | SSPH's task | UAC prompt from SSPH |
|---|---|---|
| NTP time sync | Sets the computer's clock to the server's time | May appear |
| Installing SSP | Displays the installation screen and copies SSP files to the installation folder | Does not appear |
| Updating the main SSP program | Waits for SSP to exit, overwrites the existing files with the downloaded update, and restarts SSP | Does not appear |
| Obtaining a ghost's update location | Looks up the ghost's update location (`homeurl`) | Does not appear |
| Uninstalling SSP | Deletes the SSP folder and registration information | Does not appear |

SSPH.exe itself is configured not to request administrator privileges (`asInvoker`). “May appear” in the table means that, only during NTP time sync, the main SSP program asks Windows to start SSPH with administrator privileges.

## When a UAC prompt appears

Changing the computer's clock requires Windows administrator privileges. SSPH appears in the UAC prompt asking whether to allow changes to your device only during NTP time sync.

### When it appears

- When a ghost corrects the clock through “Utilities→NTP time sync” in the right-click menu. The prompt does not appear just by selecting the menu item. It appears after the server query is complete, when the ghost actually corrects the clock.
- When a ghost starts NTP time sync on its own. A ghost can query a time server using the Sakura Script command `\![executesntp]`. If it connects, the ghost is notified through the `OnSNTPCompare` event and can correct the clock by including `\6` in its script. This is why a prompt may appear while a ghost is talking, even if you have not selected the menu item.

### Understanding the prompt

The prompt displays “SSP Helper” or “SSPH.exe” as the program name. Because SSPH.exe is not digitally signed, the publisher is shown as “Unknown”. The exact appearance varies by Windows version.

An “Unknown” publisher alone does not tell you whether the file is genuine. Select “Show more details” in the prompt and check the following:

- The program location is `data\SSPH.exe` inside your SSP folder.
- The arguments begin with `time` (the instruction for NTP time sync).

How the details are displayed also varies by Windows version. If you see a file you do not recognize, select “No”.

### Choosing “Yes” or “No”

- **Yes**<br>
  SSPH sets the computer's clock to the time obtained from the server and exits. It also accounts for the time elapsed while the prompt was open. The only change SSPH makes is to the clock.
- **No**<br>
  The clock remains unchanged. This does not affect other SSP operations.<br>
  However, the ghost is notified that the clock was corrected (the `OnSNTPCorrect` event). As a result, the ghost may talk as if it corrected the clock even though it did not change.

### When it does not appear

- When SSP is running as administrator. The main SSP program changes the clock itself, so SSPH is not used and no prompt appears.
- During automatic execution of “Automatically synchronize the clock” in Preferences. Automatic execution does not start SSPH with administrator privileges, so no prompt appears. If the main SSP program does not have permission to change the clock, such as when SSP is started normally under an administrator account with UAC enabled or under a standard user account, the clock remains unchanged. SSP only checks the difference from the server's time and reports it to the ghost.
- When Windows automatic time synchronization is enabled and the clock is within 60 seconds of the server's time. SSP leaves the clock to Windows without changing it. The same applies to NTP time sync started from the menu or by a ghost.

### Avoiding confirmation prompts

- Do not use NTP time sync. Recent versions of Windows set the clock automatically.
- “Automatically sync the clock” does not show a confirmation prompt. A prompt may appear when a ghost performs NTP time sync.
- Running SSP as administrator just to avoid confirmation prompts is not recommended. Doing so also runs all ghosts in SSP with administrator privileges.

!!! tip "ヒント"

    SSPH does not cause UAC confirmation prompts for operations other than those described here (installation, SSP updates, retrieval of ghost update locations, and uninstallation).<br>
    If a confirmation prompt appears during one of these operations, select “Show details” to check the file being launched. If you do not recognize the file, select “No”.

## Details of each operation

### Installing SSP

When you run the SSP installer (a self-extracting exe), `data\SSPH.exe` among the extracted files displays the installation screen. The “Install SSP?” confirmation shown immediately after launching the installer comes from the self-extracting component, not SSPH.

- **Installation folder**<br>
  If an SSP installation is registered for file associations, its folder is entered by default. Otherwise, the default is `%LOCALAPPDATA%\Programs\SSP`.
- **Available options**<br>
  You can choose a Start menu shortcut, file associations, a desktop shortcut, and language pack downloads. By default, the Start menu shortcut and file associations are on, and the desktop shortcut is off. Language packs are on when one is available for your language.
- **UAC-protected folders**<br>
  You cannot install under the `Program Files` or `Windows` folders because writing to them requires administrator privileges. Choose another folder (for example, `C:\Users\ユーザー名\SSP`).
- **Folders containing non-SSP files**<br>
  A confirmation appears if you select a folder that already contains files but does not contain `ssp.exe` and `data\SSPH.exe`. This is because all data in the folder will be deleted during uninstallation.

When installation is complete, SSP starts.

### Updating SSP

SSP applies an update either immediately after downloading it or the next time SSP starts if the update was downloaded and deferred. SSP copies `data\SSPH.exe` to `data\SSPH2.exe`, starts the copy, and then exits. Since SSP cannot be overwritten while it is running, `SSPH2.exe` waits for SSP to exit before starting work.

`SSPH2.exe` displays an “Updating SSP...” window and extracts the downloaded update, overwriting existing files. It then deletes the downloaded file and restarts SSP. The restarted SSP deletes `SSPH2.exe`.

For update instructions, see [Updating SSP](../howto/verup.md).

### Retrieving a ghost's update location

When SSP needs to know a ghost's update location (`homeurl`), it may ask SSPH to find it. SSPH checks as follows:

1. It reads dictionary files and other files in the ghost's `ghost\master` folder and looks for a `homeurl` entry.
2. If it cannot find one, it temporarily loads the ghost's SHIORI and retrieves the `homeurl` resource.

This runs in a separate process from SSP, which waits for up to 2 minutes. Any dialogs that open during this time are closed automatically.<br>
While SSPH is running, SSP temporarily renames executable files in the ghost's folder (except those whose names start with `perl`, `php`, or `lisp`) (for example, `xxx.exe` becomes `xxx_exe`). These executables cannot be launched during this time. Their original names are restored when SSPH finishes.

### Uninstalling SSP

When file associations are enabled, “SSP” is registered in Windows under “Installed apps” (“Programs and Features”). If you remove it from there, SSPH performs the uninstallation.

1. If SSP is running, SSPH asks you to exit it first and then exits without making any changes.
2. It displays a confirmation stating that all data, including ghosts, will be deleted. Select “Yes” to proceed.
3. Because SSPH cannot delete itself from the SSP folder, it creates a copy of itself in a temporary folder (`%TEMP%\SSPHUninstall.exe`) and launches it.
4. The copy removes registrations such as shortcuts and file associations, then deletes everything in the SSP folder (a progress window is displayed).
5. Finally, it displays a completion message.

If the SSP folder is directly under a drive root (such as `C:\`), nothing is deleted, to avoid deleting the contents of the drive.<br>
Everything in the SSP folder is deleted, including ghost data and backups. Move anything you want to keep to another location beforehand.

`SSPHUninstall.exe` is scheduled for deletion when Windows restarts. If it could not be scheduled, it may remain in the temporary folder. If it is still there, you may delete it.

## How to check whether it is genuine

Only the following 3 SSPH names are associated with SSP.

- `SSPH.exe`: Located in the `data` folder inside the SSP folder. While the installer is running, the copy in the `data` folder of the extracted temporary folder is used.
- `SSPH2.exe`: Created in the same `data` folder only while SSP is being updated.
- `SSPHUninstall.exe`: Created in the Windows temporary folder during uninstallation.

An SSPH file with any other name or in any other location may not belong to SSP. Also, the properties displayed can be modified, so check the location first.<br>
If you are unsure, compare the file you have with `data\SSPH.exe` from a copy of SSP obtained from [SSP BUGTRAQ](ssp.md#ssp-bugtraq).
