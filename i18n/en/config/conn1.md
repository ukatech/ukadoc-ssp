# Settings: Connection(1)

This page explains the Connection(1) page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

Use this page to configure network connection settings.

Generally, you should not need to change these settings, but you may need to configure them to perform network updates and similar operations from a machine behind a firewall.

!!! tip "ヒント"

    Some settings are for connection environments that are rarely seen today. Consider them a glimpse of history.

## Settings

### General

- **Network protocols to use**<br>
  Choose how to use IPv4 and IPv6.<br>
  Leaving this set to \[Auto\] is normally fine.<br>
  IPv4=>IPv6 and IPv6=>IPv4 attempt name resolution and other operations using the first protocol, then the second.
- **Verify server certificates for SSL/TLS connections**<br>
  Normally, leave this ON. Try turning it OFF temporarily only if you have problems communicating with a server that supports SSL or similar protocols.<br>
  The mail checker (POP3S) and similar features can be [configured separately](pop.md), so you do not need to configure them here.

### Proxy server settings

- **Automatically use Windows settings**<br>
  Uses the Internet Explorer proxy settings. This is enabled by default.<br>
  If you are unsure about these settings, we recommend keeping this checked.<br>
  While this is checked, you cannot change Use a proxy server or the proxy server type, name, and port number fields below it.
- **Use a proxy server**<br>
  If you know your proxy server details, enter its type, name, and port number below and check this box to retrieve data through the proxy server for features such as the headline sensor.<br>
  Choose HTTP, HTTPS, SOCKS4, or SOCKS5 as the type.
- **Username/Password**<br>
  Set the username and password for a cache server that requires user authentication. These fields may be left blank.

### Network connection prompts

- **When not connected to the Internet**<br>
  In dial-up environments only, check this to monitor the connection status and control network connections automatically.<br>
  Do not use this in other environments.
- **Always between the following times**<br>
  When ON, automatic network connections for features such as headline checks are prohibited between the specified start and end times. This is disabled by default, and the default time range is 7:00–23:00. If the start time is later than the end time (such as 23:00–3:00), the range spans midnight.<br>
  However, if you manually request a headline check or a ghost requests a mail check, a dialog will ask whether to connect.

### Clock synchronization

Specify the SNTP/HTTP server to use for NTP time sync.<br>
The default \[RANDOM\] setting also works without specifying a server, so we recommend leaving it as is unless you encounter a problem.

- **SNTP server / HTTP server**<br>
  Select the type of server to use for NTP time sync.<br>
  Time synchronization using HTTP is not very accurate. Use it only when SNTP is unavailable, such as behind a firewall.
- **Synchronize clock automatically**<br>
  Automatically synchronizes the clock at the specified interval. The interval is set in hours, from 1 to 999 hours. This is disabled by default, and the default interval is 48 hours.<br>
  This cannot be selected when SSP is started normally under an administrator account with UAC enabled. Standard users may see a confirmation dialog (UAC) each time the clock is adjusted. Even if this setting is off, a confirmation dialog may appear when a ghost performs NTP time sync. For details, see [About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき).

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” in the upper-right corner of the dialog does the same.
