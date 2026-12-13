# Basic usage: Updating SSP

You may need to update SSP when a problem is found or new features are added.<br>
You can update it from the right-click menu or configure it to update automatically. The right-click menu is the easiest option.

## Updating from the right-click menu

![Diagram of the SSP update process](../assets/screenshots/howto/verup/flow.svg)

1. **Right-click** and select “Utilities” → “Check for SSP updates”. SSP will check for updates.
2. If an update is available, a dialog will ask whether to download it. Select “Yes” to start the download.
3. When the download is complete, SSP will restart automatically with the new version.

![Dialog shown when an update is found](../assets/screenshots/howto/verup/dialog-sspupdatecheck.png)

!!! tip "ヒント"

    Note that *all ghosts will close automatically* and SSP will restart when the download is complete.

### Checking for SSP updates automatically

Under “General” in Preferences, you can enable “Automatically check for SSP updates” to check for updates periodically.<br>
This checkbox has three states.

- When checked, updates are downloaded automatically and applied the next time SSP starts.
- When gray (showing a horizontal bar), SSP asks whether to update when an update is available.
- When unchecked, SSP does not check automatically.

⇒　See the [“General”](../config/ippan.md) page for details.

## Updating manually

If you cannot use the right-click menu or want a specific version, download the update and apply it yourself.

### 1. Download the update file

Update files are available from [SSP BUGTRAQ](../about/ssp.md#ssp-bugtraq).<br>
The download page offers the following files.

| Type | When to use it |
|---|---|
| Incremental version (EXE) / Incremental version (ZIP) | Use these to update an existing SSP installation to a newer version. They contain only changed files, so they are smaller. |
| Full version (EXE) / Full version (ZIP) | Use these for a major version upgrade or a complete reinstallation. |

[Some older versions are also available](../about/ssp.md#過去のアーカイブ入手先).<br>
Use them if you want to update to a specific version or return to an older version. An incremental version is sufficient in these cases too.

### 2. Exit the current instance of SSP

If SSP is still running, overwriting the files will fail.

### 3. Overwrite the existing files with the downloaded files

When you run an “EXE” file, a screen asks for the installation location, just as it does during installation.<br>
Specify the folder containing your current SSP installation as the destination and overwrite the files.

For a “ZIP” file, extract its contents and use them to overwrite the files in your current SSP folder.

!!! tip "ヒント"

    The incremental version (EXE) is intended to update an existing SSP installation. It cannot be used for a first-time installation. Use the full version (EXE) and follow the steps in “[Installation and startup](boot.md)”.

## If an error occurs during the update

If an error occurs, either the download or the file overwrite has failed.<br>
Check the message to determine which one failed.<br>
A message such as “The archive is corrupted” means the download failed. Download it again.

!!! tip "ヒント"

    If the download fails repeatedly, you could try using a dedicated download application instead of a web browser.

Other errors may have several possible causes.<br>
The “[Frequently asked questions](../about/faq.md)” page also has some troubleshooting advice.
