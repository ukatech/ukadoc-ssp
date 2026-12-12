# Options: Mail

This page explains the Mail page of the dialog opened by selecting Preferences in the Options submenu of the right-click menu.

Use this page to configure the mail checking feature.

These settings control SSP's feature for checking whether you have received mail.

## Settings

- **Also retrieve mail headers (subject and other information)**<br>
  Retrieves mail headers so the ghost can analyze information such as the subject.<br>
  Disable this if you do not want to pass headers to the ghost.
- **Report the number of new messages as the mail count**<br>
  Normally, the ghost will say something like “You have XX messages,” but this is the number of messages remaining on the server, not the number of new messages.<br>
  Enable this setting to have the ghost report the number of new messages instead of the number on the server.
- **Show a message only when there is new mail**<br>
  The ghost will announce mail only when there are new messages.

### Sound to play when mail arrives

Plays the sound file specified here when new mail arrives. Use the “Browse...” button to select a file, “None” to clear the sound setting, and “Play” to preview the selected sound.

### Account settings

To add an account, click “Add...”. To delete one, select it from the list below and click “Delete”.<br>
To edit settings, click “Change...”. You can use “Copy” to create a new account by duplicating existing settings.

- **Account name**<br>
  Enter a name that is easy for you to recognize. It will appear in the mail checking menu.
- **Type**<br>
  Supports XOAUTH2-POP3/APOP/standard POP3, XOAUTH2-IMAP4/IMAP4, and NNTP.<br>
  Configure this according to the instructions from your provider or other mail service.<br>
  Normally, you should be able to connect using POP3 or APOP.<br>
  XOAUTH2-POP3/XOAUTH2-IMAP4 use what is known as “modern authentication”.<br>
  When using this feature, enter your email address as the user ID and your access token as the password.<br>
  For instructions on obtaining an access token (Bearer token), see the developer help or other documentation for each service.
- **Server**<br>
  Enter the address of the POP server where your mail is stored.<br>
  Your provider's documentation should normally include an item such as “POP server address”; copy it here using half-width characters.<br>
  For NNTP only, you can use special notation such as nntp.example.com/`fj.*`, with a group name (or a pattern containing wildcards) after the slash.
- **Port number**<br>
  Normally, you can leave this at the default.<br>
  Change it only if you have been given a specific port number.
- **User ID/password**<br>
  Enter the user ID and password for your mail account.<br>
  Note that these are normally different from the username and password used to connect to the Internet.<br>
  When using XOAUTH2 features, enter your email address and access token, respectively.<br>
  When connecting to an NNTP server that does not require authentication, use guest/guest.
- **Use SSL/TLS to connect to the server**<br>
  Protects information by encrypting the connection to the mail server with SSL/TLS.<br>
  You can normally connect without enabling this, but some services, such as GMail, always require it.
- **Verify the SSL/TLS server certificate**<br>
  This is an additional setting for the SSL/TLS feature above. Normally, leave it enabled.<br>
  Some free services and others may produce connection errors unless this is disabled.
- **Automatic check**<br>
  Automatically checks for mail at the specified interval.<br>
  Avoid setting the interval too short.

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” in the upper-right corner of the dialog does the same.
