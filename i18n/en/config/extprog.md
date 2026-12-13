# Preferences: External applications

This page describes the External applications page of the dialog opened by selecting Preferences in the Options submenu of the right-click menu.

On this page, you can configure applications launched by SSP.

These settings specify applications that SSP launches as needed. Default applications are usually detected automatically, so you do not necessarily need to configure them.

## Settings

### Browser settings

Configure the browser used to open URLs from recommendations and other sources.<br>
Set this if you want to use a different browser.<br>
If left blank, the default browser is normally used, so you generally do not need to change this setting.<br>
Use the "Browse..." button for each field to select an executable file (.exe).

### File manager settings

Configure the file manager launched when needed, such as when you select "Open" from the Explorer right-click menu.<br>
If left blank, Windows Explorer is normally used, so you do not need to change this setting.

### Editor settings

Configure the application used to open text files from a ghost.<br>
If left blank, the default application, such as Notepad, is normally used, so you generally do not need to change this setting.

**Arguments**: Specify the arguments passed to the editor. You can enter these only when an editor is specified.<br>
%1 is replaced with the file name (full path), and %2 with the line selected when the file was opened (a number).

### Mail client settings

Configure the mail client used when a ghost requests that the mail client be launched or a new email be created.<br>
If left blank, the default mail client is normally used, so you generally do not need to change this setting.

**Arguments**: Specify the arguments used only when sending a new email. You can enter these only when a mail client is specified. This determines how the email address is passed to the mail client when a request to create a new email is received. Settings differ by mail client, so see its documentation for details.

The %1 placeholder is replaced with "mailto:address", including the quotation marks.

If a mail client is specified in a [mail check account](pop.md), that account's settings take priority.

Example for EdMax:　/A="%1"<br>
Example for Becky!Ver2:　"%1"<br>
Example for Outlook Express:　/mailurl:%1

### Version control tools

By running Subversion or Git from SSP, you can perform version control updates using the same operation as updating a regular ghost.<br>
Here, you can manually select which of these tools to run.<br>
They are normally detected automatically, so you do not need to configure this.

- **Subversion**<br>
  If left blank, SSP automatically searches for TortoiseSVN.
- **Git**<br>
  If left blank, SSP automatically searches for TortoiseGit.

In both cases, the setting is saved only if a file exists at the entered path.

**Notes**:<br>
※If both the browser and mail client fields are blank, the settings in the "Internet" Control Panel are used.<br>
※If the file manager field is blank, Windows Explorer is used.<br>
※If the editor field is blank, the application associated with .txt files is used. This is usually Notepad.

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark at the upper right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark at the upper right of the dialog does the same.
