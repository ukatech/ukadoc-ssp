# Basic usage: Updating SSP

You may need to update SSP when a problem is discovered, new features are added, or for other reasons.

## Updating from the right-click menu

You can check for SSP updates by clicking "Check for SSP updates" under "Utilities" in the right-click menu.<br>
![Dialog shown when an update is found](../assets/screenshots/howto/verup/dialog-sspupdatecheck.png)<br>
If an update is available, a dialog asks whether to download it. Click "Yes" to start the update.

!!! tip "ヒント"

    Note that *all ghosts will close automatically* and restart when the download is complete.

### Checking for SSP updates automatically

You can configure SSP to check for updates automatically at regular intervals under "General" in Preferences.

⇒ See the [General](../config/ippan.md) page for details.

## Updating manually

To download and install an update manually, follow these steps.

### 1,Download the differential file

Update files are available from [SSP BUGTRAQ](http://ssp.shillest.net/).<br>
In addition to the latest version, some older versions of SSP are also available (as of 2014, they are prominently displayed on the left side of the page).<br>
If both fullset (the full package) and diff (the differential file) are available, you can use either to update, but the differential file will be smaller.

SSP BUGTRAQ also usually offers [some older versions](../about/links.md) in addition to the latest version.<br>
Use these if you want to update to a specific version rather than the latest, or downgrade (you can use the differential file in those cases too).

### 2,Exit the current version of SSP

If SSP is still running, the files cannot be overwritten successfully.

### 3,Extract and overwrite with the new version

Run the EXE file to extract it, just as you did when installing SSP.<br>
In most cases, you can extract it to the same folder as the current version and overwrite the existing files.

## If an error occurs during an update

If an error occurs, either the download or the file overwrite has failed.<br>
Check the message to determine which one applies.<br>
A message such as "The archive is corrupted" means the download failed. Download it again.

!!! tip "ヒント"

    If the download fails after several attempts, you might try using a dedicated download application instead of a web browser.

There are several possible causes for other errors.<br>
See the [FAQ](../about/faq.md) page for some possible solutions.
