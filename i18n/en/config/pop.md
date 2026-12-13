# Preferences: Mail

This page describes the Mail page of the dialog opened by selecting Preferences in the Options submenu of the right-click menu.

Use this page to configure mail checking.

These settings control SSP's feature for checking whether you have received mail.

## Settings

- **Retrieve mail headers too (including subject and other information)**<br>
  Retrieves mail headers so that the ghost can analyze them, including the subject.<br>
  Turn this off if you do not want to pass headers to the ghost.
- **Report the number of new messages as the mail count**<br>
  Normally, the ghost will tell you how many messages you have, but this is the number of messages remaining on the server, not the number of new messages.<br>
  Enable this setting to have the ghost report the number of new messages instead of the number on the server.
- **Show a message only when new mail arrives**<br>
  The ghost will tell you about mail only when there are new messages.

### Sound to play when mail arrives

When new mail arrives, the sound file specified here is played. Use the "Browse..." button to select a file, the "None" button to clear the sound setting, and the "Play" button to preview the selected sound.

### Account settings

To add an account, click "Add...". To delete one, select it from the list below and click "Delete".<br>
To edit settings, click "Change...". You can use the "Copy" button to create a new account by duplicating existing settings. Use the "▲" and "▼" buttons to change the order of accounts in the list. Use the checkboxes on the left of the list to enable or disable mail checking for each account.

The following settings appear in the account settings dialog opened by "Add..." or "Change...". If "Account name", "Server", or "User ID" is blank, the dialog will not close when you click "OK".

- **Account name**<br>
  Enter a name that is easy for you to recognize. It will appear in the mail check menu.
- **Type**<br>
  XOAUTH2-POP3/APOP/regular POP3, XOAUTH2-IMAP4/IMAP4, and NNTP are supported.<br>
  Refer to the instructions provided by your provider or other mail service when configuring this setting.<br>
  Usually, you should be able to connect using POP3 or APOP.<br>
  XOAUTH2-POP3 and XOAUTH2-IMAP4 use what is known as "modern authentication".<br>
  When using this feature, enter your email address as the user ID and your access token as the password.<br>
  For information on obtaining an access token (Bearer token), refer to the developer help for each service.
- **Server**<br>
  Enter the address of the POP server where your mail is stored.<br>
  Your provider's documentation should normally contain an item such as "POP server address"; copy it here using half-width characters.<br>
  For NNTP only, you can use special notation such as nntp.example.com/`fj.*`, with a group name (or a pattern containing wildcards) after the slash.
- **Port number**<br>
  Usually, you can leave this at the default.<br>
  Change it only if you have been given a specific port number.<br>
  Clicking "<< Default port number" enters the default port number for the selected type and the state of "Use SSL/TLS to connect to the server" below. Without SSL/TLS, the ports are 110 for POP3 types, 143 for IMAP4 types, and 119 for NNTP. With SSL/TLS, they are 995 for POP3 types, 993 for IMAP4 types, and 563 for NNTP.
- **User ID/Password**<br>
  Enter your mail user ID and password.<br>
  Note that these are normally different from the username and password assigned for your internet connection.<br>
  When using XOAUTH2, use your email address and access token instead, respectively.<br>
  When connecting to an NNTP server that does not require authentication, enter guest/guest.
- **Use SSL/TLS to connect to the server**<br>
  Protects information by encrypting the connection to the mail server with SSL/TLS.<br>
  You can usually connect without enabling this, but some services, such as GMail, always require it.
- **Verify the SSL/TLS server certificate**<br>
  This is an additional setting for the SSL/TLS feature above. Normally, leave it on.<br>
  Some free services and others may produce communication errors unless this is turned off.
- **Mail client and arguments**<br>
  Specify the program used to launch the mail client for each account. Leave this blank to launch the default mail client. You can also specify a URL. Use "Browse..." to select an executable file (.exe).<br>
  "Arguments" are used only when sending a new message. `%1` is replaced with `mailto:アドレス`.
- **Automatic checking**<br>
  Automatically checks for new mail at the specified interval. Set the interval in minutes, from 10 to 9999.<br>
  Avoid setting an excessively short interval.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" in the upper-right corner of the dialog does the same.
