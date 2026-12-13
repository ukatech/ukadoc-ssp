# Basic usage: Installing and starting SSP

This page explains how to install SSP on your computer and start it.<br>
SSP comes with an installer, so you don't need to extract files or decide where to put them.

## Installing SSP

### 1. Download SSP

On the [SSP BUGTRAQ](../about/ssp.md#ssp-bugtraq) download page, download the "Full set (EXE)".<br>
The download page offers the following 4 options. If you're not sure which to choose, select "Full set (EXE)".

| Type | When to use it |
|---|---|
| Full set (EXE) | For installing SSP for the first time or reinstalling it. Includes an installer. |
| Full set (ZIP) | For placing the files wherever you like without using an installer. |
| Update package (EXE) / Update package (ZIP) | For updating an existing SSP installation to a newer version. See [Updating SSP](verup.md). |

### 2. Run the installer

Double-click the downloaded file to run it.<br>
When asked whether you want to install SSP, select "Yes".

### 3. Review the installation screen

![Diagram of the installation screen](../assets/screenshots/howto/boot/installer.svg)

The diagram above shows the layout of the screen; some details differ from the actual screen.

1. This is the installation folder. You can leave it at the default location.<br>
   To install SSP elsewhere, change the path or select "Browse..." and choose a folder.
2. These are the installation options. See "Installation screen options" below for details.
3. This is the "Install" button. Select it to start copying the files.

SSP starts automatically when the files have been copied.

#### About the installation folder

- The default location is `C:\Users\ユーザー名\AppData\Local\Programs\SSP`. If an SSP installation is registered for file associations, its folder is selected by default instead.
- You cannot install SSP in a folder protected by Windows, such as under `Program Files` or `Windows`. If you select one, you will be asked to specify another folder. Choose a different folder (for example, `C:\Users\ユーザー名\SSP`).
- If you select a folder containing files from other software, a confirmation screen appears. This is because all data in the folder will be deleted when you uninstall SSP. Choose a folder that does not contain other software.

#### Installation screen options

- **Create a shortcut in the Start menu**<br>
  Adds "SSP" to the Start menu, so you can start it from there next time. This is on by default.<br>
  If you turn this off, the next 2 options will not be set either.
- **Associate files**<br>
  Lets you add ghosts and other content by double-clicking `.nar` files. SSP will also appear in Windows "Installed apps", where you can uninstall it. This is on by default.
- **Create a shortcut on the desktop**<br>
  Adds an "SSP" shortcut to the desktop. This is off by default.
- **Download language pack**<br>
  Downloads additional data for using the SSP interface in a language other than Japanese. You can select this only if a pack is available for your language, and it is on by default. It cannot be selected in Japanese or English environments because no corresponding language pack is available.

You can change these settings later under [General](../config/ippan.md) in Preferences.

!!! tip "ヒント"

    You can also use SSP without the installer by extracting the "Full set (ZIP)" wherever you like and running `ssp.exe` inside it.<br>
    In this case, shortcuts and file associations are not created. If needed, you can set them up later under [General](../config/ippan.md) in Preferences.

!!! tip "ヒント"

    Antivirus software may display a warning during download or installation.<br>
    If this happens, see "About antivirus false positives" on the [SSP BUGTRAQ](../about/ssp.md#ssp-bugtraq) download page.

## Starting SSP

SSP starts automatically when installation is complete.<br>
When a character and a speech bubble appear on your desktop, SSP has started successfully.

The ghost shown immediately after installation is "Emily/Phase4.5". Three characters appear: Emily, Teddy, and Emilio.

### Starting SSP next time

Use one of the following methods to start SSP later:

- Select "SSP" from the Start menu, if you created a Start menu shortcut during installation.
- Double-click the "SSP" shortcut on the desktop, if you created a desktop shortcut during installation.
- Run `ssp.exe` in the installation folder.

### Exiting SSP

**Right-click** the character and select "Exit" or "Exit all".<br>
For details, see the [right-click menu](rclick.md#終了と全て終了).

## Starting SSP when your computer starts

Once you've spent some time with a ghost, you may want SSP to start automatically when you start your computer.<br>
You can use SSP's Explorer to set it to start with a ghost of your choice.

1. **Right-click** the character and select "Utilities"→"Explorer".
2. **Right-click** the ghost you want to start from the list and select "Start this ghost automatically when the OS starts".

This creates a shortcut (`SSP-Startup`) in the Windows Startup folder to start SSP with the selected ghost. SSP will start automatically the next time you start your computer.<br>
For details, see [Explorer: Right-click/Utilities menu](../functions/explorer/menu.md).

To stop this, delete `SSP-Startup` from the Startup folder. To open the Startup folder, enter `shell:startup` in the address bar of Windows Explorer and press Enter.

!!! tip "ヒント"

    Immediately after Windows starts, characters may appear in front of other windows you are working in.<br>
    If this bothers you, turn on "Show ghosts behind other windows at startup" under [Ghost (1)](../config/ghost.md) in Preferences.

## Choosing the ghost to start with

You can choose which ghost appears when SSP starts under [Ghost (1)](../config/ghost.md) in Preferences.

- Start with the ghost that was active when SSP last closed. This is the default.
- Start with a randomly selected ghost.
- Open Explorer each time SSP starts and select a ghost.

### Startup options

You can also start `ssp.exe` with several options (command-line switches).<br>
For details, see the [list of startup options](../functions/option.md).

## Uninstalling SSP

If you enabled "Associate files" during installation, you can uninstall SSP from Windows "Installed apps".

1. Exit SSP.
2. Open Windows "Installed apps", select "SSP", and uninstall it.
3. When the confirmation screen warns that all data, including ghosts, will be deleted, select "Yes".

Uninstalling SSP deletes everything in its folder, including any ghosts and shells you added. Move anything you want to keep to another location first.<br>
For details on how this works, see [About SSPH](../about/ssph.md#sspのアンインストール).

If "SSP" does not appear in "Installed apps", exit SSP and delete its folder.
