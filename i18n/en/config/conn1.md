# Settings: Connection (1)

This page explains the "Connection (1)" page of the dialog opened by selecting "Preferences" in the "Options" submenu of the right-click menu.

Use this page to configure network connection settings.

In most cases, you should not need to change these settings, but you may need to configure them to perform network updates and similar operations from a machine behind a firewall.

!!! tip "ヒント"

    Some settings are intended for connection environments that are rarely seen today. Consider them a glimpse into the past.

## Settings

### General

- **Network protocol to use**<br>
  Configure how IPv4 and IPv6 are used.<br>
  Leaving this set to \[Auto\] is normally fine.<br>
  IPv4=>IPv6 and IPv6=>IPv4 attempt name resolution and other operations using the first protocol, then the second.
- **Verify server certificates for SSL/TLS connections**<br>
  Normally, leave this ON. Try turning it OFF temporarily only if you have trouble communicating with a server that supports SSL or similar protocols.<br>
  The mail checker (POP3S) and similar features can be [configured separately](pop.md), so you do not need to configure them here.

### Proxy server settings

- **Automatically use Windows settings**<br>
  Uses the Internet Explorer settings for the proxy.<br>
  If you are unsure about the settings, we recommend leaving this checked.
- **Use a proxy server**<br>
  If you know your proxy server, enter its name and port number in the fields below and check this option to retrieve data through the proxy server for features such as the headline sensor.
- **Username / Password**<br>
  Set the username and password for a cache server that requires user authentication. You can leave these fields blank.

### Network connection prompts

- **When not connected to the Internet**<br>
  For dial-up connections only, check this option to monitor the connection status and automatically control the network connection.<br>
  Do not use this option in other environments.
- **Always during the following hours**<br>
  When ON, prevents automatic network connections during the specified hours, such as headline checks outside Tele-Hodai hours.<br>
  However, if you manually request a headline check or a ghost requests a mail check, a dialog will ask whether to connect.

### Clock synchronization

Specify the SNTP/HTTP server used for NTP time sync.<br>
The default \[RANDOM\] setting also works without specifying a server, so we recommend leaving it as is unless you encounter a problem.

- **SNTP server / HTTP server**<br>
  Select the type of server used for NTP time sync.<br>
  HTTP time synchronization is not very accurate. Use it only when SNTP is unavailable, such as behind a firewall.
- **Synchronize clock automatically**<br>
  Automatically synchronizes the clock at the specified interval. The interval can be set in hours.<br>
  This option is unavailable when SSP is started normally under an administrator account with UAC enabled. For standard users, a confirmation dialog (UAC) may appear each time the clock is adjusted. Even if this setting is off, a confirmation dialog may appear when a ghost synchronizes the time. For details, see "[About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき)".

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark in the upper-right corner of the dialog does the same.
