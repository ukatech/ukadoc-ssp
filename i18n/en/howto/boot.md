# Basic usage: Installation and startup

This page explains how to install SSP on your computer and start it.<br>
SSP comes with an installer, so you don't need to extract files or decide where to put them.

## Install SSP

### 1. Download

On the [SSP BUGTRAQ](../about/ssp.md#ssp-bugtraq) download page, download the “Full set (EXE)”.<br>
There are 4 versions on the download page. If you're not sure which to choose, select “Full set (EXE)”.

| Type | When to use it |
|---|---|
| Full set (EXE) | For a first-time installation or reinstallation. Includes an installer. |
| Full set (ZIP) | For placing the files wherever you like without using an installer. |
| Update (EXE) / Update (ZIP) | For updating an existing SSP installation to a newer version. See “[Updating SSP](verup.md)”. |

### 2. Run the installer

Double-click the downloaded file to run it.<br>
When asked “Do you want to install SSP?”, select “Yes”.

### 3. Check the installation screen

![Diagram of the installation screen](../assets/screenshots/howto/boot/installer.svg)

The diagram above shows the layout of the screen; some details differ from the actual screen.

1. This is the installation destination. You can leave it at the default location.<br>
   To install elsewhere, change the path or select “Browse...” and choose a location.
2. These are the installation options. See “Installation screen options” below for details.
3. This is the “Install” button. Select it to start copying files.

SSP starts automatically when copying is complete.

#### Installation destination

- The default location is `C:\Users\ユーザー名\AppData\Local\Programs\SSP`. If an SSP installation is registered for file associations, its folder is selected by default instead.
- You cannot install SSP in a folder protected by Windows, such as under `Program Files` or `Windows`. If you select one, you will be asked to choose another folder, so select a different one (for example, `C:\Users\ユーザー名\SSP`).
- If you select a folder containing files from other software, a confirmation screen appears. This is because all data in that folder will be deleted when you uninstall SSP. Choose a folder that does not contain other software.

#### Installation screen options

- **Create a Start menu shortcut**<br>
  Adds “SSP” to the Start menu, so you can start it from there in the future. This is on by default.<br>
  If you turn this off, the following 2 options are also not set up.
- **Associate files**<br>
  Lets you add ghosts and other content by double-clicking `.nar` files. It also adds SSP to Windows “Installed apps”, where you can uninstall it. This is on by default.
- **Create a desktop shortcut**<br>
  Places an “SSP” shortcut on your desktop. This is off by default.
- **Download language pack**<br>
  Downloads additional data for using SSP's interface in a language other than Japanese. You can select this only if a pack is available for your language, and it is on by default.

You can change these settings later under “[General](../config/ippan.md)” in Preferences.

!!! tip "ヒント"

    You can also use SSP without the installer by extracting the “Full set (ZIP)” wherever you like and running `ssp.exe` inside it.<br>
    In this case, shortcuts and file associations are not created. If needed, you can set them up later under “[General](../config/ippan.md)” in Preferences.

## Start SSP

SSP starts automatically when installation is complete.<br>
When a character and a speech balloon appear on your desktop, SSP has started successfully.

The initial ghost is “Emily/Phase4.5”. Three characters appear: Emily, Teddy, and Emilio.

### Starting SSP later

From the next time onward, use any of the following methods to start SSP.

- Select “SSP” from the Start menu, if you created a Start menu shortcut during installation.
- Double-click the “SSP” shortcut on the desktop, if you created a desktop shortcut during installation.
- Run `ssp.exe` in the installation folder.

### Exit SSP

**Right-click** the character and select “Exit” or “Exit all”.<br>
For details, see “[Right-click menu](rclick.md#終了と全て終了)”.

## Start SSP when your computer starts

Once you've spent some time with your ghosts, you may want SSP to start automatically when you start your computer.<br>
You can use SSP's Explorer to configure it to start with a ghost of your choice.

1. **Right-click** the character and select “Utilities”→“Explorer”.
2. Select and **right-click** the ghost you want to start from the list, then select “Start this ghost automatically when the OS starts”.

This creates a shortcut (`SSP-Startup`) in the Windows Startup folder to start SSP with the selected ghost. SSP will start automatically the next time you start your computer.<br>
For details, see “[Explorer: Right-click/Function menu](../functions/explorer/menu.md)”.

To stop this, delete `SSP-Startup` from the Startup folder. You can open the Startup folder by entering `shell:startup` in the Windows Explorer address bar and pressing Enter.

!!! tip "ヒント"

    Immediately after Windows starts, characters may appear in front of other windows you're working in.<br>
    If this bothers you, turn on “Show ghosts behind other windows at startup” under “[Ghost (1)](../config/ghost.md)” in Preferences.

## Choose a startup ghost

You can choose which ghost appears when SSP starts under “[Ghost (1)](../config/ghost.md)” in Preferences.

- Start with the ghost that was active when SSP last exited. This is the default.
- Select one ghost at random and start with it.
- Open Explorer each time SSP starts and choose a ghost.

### Startup options

You can also start `ssp.exe` with various options (command-line switches).<br>
For details, see “[Startup options list](../functions/option.md)”.

## Uninstall SSP

If you turned on “Associate files” during installation, you can uninstall SSP from Windows “Installed apps”.

1. Exit SSP.
2. Open Windows “Installed apps”, select “SSP”, and uninstall it.
3. Select “Yes” on the confirmation screen warning that all data, including ghosts, will be deleted.

Uninstalling deletes everything in the SSP folder, including any ghosts and shells you have added. Move anything you want to keep to another location first.<br>
For details on how this works, see “[About SSPH](../about/ssph.md#sspのアンインストール)”.

If “SSP” does not appear in “Installed apps”, exit SSP and then delete the SSP folder.
