# Basic usage: Updating SSP

You may need to update SSP when a problem is found or new features are added.<br>
You can update it from the right-click menu or set it to update automatically. Using the right-click menu is the easiest method.

## Updating from the right-click menu

![Diagram of the SSP update process](../assets/screenshots/howto/verup/flow.svg)

1. **Right-click** and select “Utilities”→“Check for SSP updates” to check for updates to SSP.
2. If an update is available, a dialog will ask whether you want to download it. Select “Yes” to start the download.
3. When the download finishes, SSP will automatically restart with the new version.

![Dialog shown when an update is found](../assets/screenshots/howto/verup/dialog-sspupdatecheck.png)

!!! tip "ヒント"

    Note that *all ghosts will close automatically* and SSP will restart when the download finishes.

### Checking for SSP updates automatically

Under “General” in Preferences, you can use “Automatically check for SSP updates” to check for updates periodically.<br>
This checkbox has three states.

- When checked, updates are downloaded automatically and applied the next time SSP starts.
- When gray (showing a horizontal bar), SSP asks whether to update when an update is available.
- When unchecked, SSP does not check for updates automatically.

⇒　See the [“General”](../config/ippan.md) page for details.

## Updating manually

If you cannot use the right-click menu or want a specific version, download and apply the update yourself.

### 1. Download the update file

Update files are available from [SSP BUGTRAQ](../about/ssp.md#ssp-bugtraq).<br>
The download page offers the following files.

| Type | When to use it |
|---|---|
| Incremental version (EXE)・Incremental version (ZIP) | Use these to update an existing SSP installation to a newer version. They contain only changed files, so they are smaller. |
| Full package (EXE)・Full package (ZIP) | Use these for major version upgrades or a complete reinstallation. |

[Some older versions are also available](../about/ssp.md#過去のアーカイブ入手先).<br>
Use these when you want to update to a specific version or return to an older version. An incremental version is also suitable in these cases.

### 2. Close the current instance of SSP

If SSP is still running, overwriting the files will fail.

### 3. Overwrite the files with the downloaded files

Run the “EXE” file to open the same screen used during installation.<br>
The destination is already set to the folder where SSP is installed. Continue with this setting to overwrite the files.<br>
If you are updating an SSP installation that is not registered with file associations, change the destination to that SSP folder before proceeding.

For a “ZIP” file, extract its contents and use them to overwrite the files in the SSP folder you currently use.

!!! tip "ヒント"

    The incremental version (EXE) is intended for updating an existing SSP installation. It cannot be used for a first-time installation. Follow the steps in “[Installation and startup](boot.md)” and use the full package (EXE).

## If an error occurs during an update

If an error occurs, either the download or the file overwrite has failed.<br>
Check the message to determine which one failed.<br>
A message such as “The archive is corrupted” indicates that the download failed. Download it again.

!!! tip "ヒント"

    If the download fails repeatedly, you could try using a dedicated download application instead of a web browser.

Other errors may have several possible causes.<br>
The “[Frequently asked questions](../about/faq.md)” page also describes some possible solutions.
