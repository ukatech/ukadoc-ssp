# Settings: External applications

This page explains the External applications page in the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

On this page, you can configure the applications launched by SSP.

These settings control applications that SSP launches when needed. Default applications are usually detected automatically, so you do not necessarily need to configure them.

## Setting descriptions

### Browser settings

This setting specifies the browser used to open URLs from recommendations and elsewhere.<br>
Configure it if you want to use a different browser.<br>
If left blank, the default browser (Internet Explorer in most cases) is normally used, so you probably do not need to change it.

### File manager settings

This setting specifies the file manager launched when needed, such as when you select Open from the Explorer right-click menu.<br>
If left blank, Windows Explorer is normally launched, so you do not need to change it.

### Editor settings

This setting specifies the application used to open text files from a ghost.<br>
If left blank, the default application, such as Notepad, is normally used, so you probably do not need to change it.

**Arguments**: You can specify arguments to pass to the editor.<br>
%1 is replaced with the file name (full path), and %2 with the selected line when the file is opened (a number).

### Mail client settings

This setting specifies the mail client used when a ghost requests that a mail client be launched or a new message be created.<br>
If left blank, the default mail client is normally used, so you probably do not need to change it.

**Arguments**: Specify arguments used only when sending a new message. This determines how the email address is passed to the mail client when a request to create a new message is received. The settings differ by mail client, so consult its documentation.

The %1 portion is replaced with "mailto:address".

Example for EdMax:　/A="%1"<br>
Example for Becky! Ver2:　"%1"<br>
Example for Outlook Express:　/mailurl:%1

### Version control tools

By running Subversion or Git from SSP, you can update using a version control tool in the same way you would update a regular ghost.<br>
Here, you can manually select which of these tools to run.<br>
They are normally detected automatically, so you do not need to configure this.

- **Subversion**<br>
  If left blank, SSP automatically searches for TortoiseSVN.
- **Git**<br>
  If left blank, SSP automatically searches for TortoiseGit.

**Notes**:<br>
※ If both the browser and mail client fields are blank, the settings in the Internet Control Panel are used.<br>
※ If the file manager field is blank, Windows Explorer is used.<br>
※ If the editor field is blank, the application associated with .txt files is used. This is normally Notepad.

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" button at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" button at the top right of the dialog does the same.
