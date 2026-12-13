# Options: Connection (1)

This page explains the Connection (1) page of the dialog opened by selecting Preferences in the Options submenu of the right-click menu.

This page contains network connection settings.

Normally, you should not need to change these settings, but you may need to configure them to perform network updates or other operations from a machine behind a firewall.

!!! tip "ヒント"

    Some settings are for connection environments that are rarely seen today. Think of them as a glimpse into the past.

## Settings

### General

- **Network protocol to use**<br>
  Specifies how IPv4 and IPv6 are used.<br>
  Leaving this set to \[Auto\] is normally fine.<br>
  IPv4=>IPv6 and IPv6=>IPv4 try name resolution and similar operations in the indicated order, from the first to the second.
- **Verify server certificates for SSL/TLS connections**<br>
  Normally, leave this ON. Try turning it OFF temporarily only if you have trouble communicating with a server that supports SSL or similar protocols.<br>
  Note that the mail checker (POP3S) and similar features can be [configured separately](pop.md) and do not need to be configured here.

### Proxy server settings

- **Automatically use Windows settings**<br>
  Uses the InternetExplorer proxy settings. Enabled by default.<br>
  If you are unsure about the settings, we recommend leaving this checked.<br>
  While this is checked, you cannot change “Enable proxy” or the proxy server type, name, and port number fields below it.
- **Enable proxy**<br>
  If you know your proxy server details, enter its type, name, and port number in the fields below and check this option. The headline sensor and similar features will then retrieve data through the proxy server.<br>
  Choose HTTP, HTTPS, SOCKS4, or SOCKS5 as the type.
- **Username / password**<br>
  Sets the username and password for a cache server that requires user authentication. You can leave these blank.

### Network connection prompts

- **When not connected to the Internet**<br>
  In dial-up environments only, check this to monitor the connection status and control the network connection automatically.<br>
  Do not use this in other environments.
- **Always between the following times**<br>
  When ON, this prevents automatic network connections for headline checks and similar operations between the specified start and end times. It is disabled by default, with a time range of 7:00–23:00. If the start time is later than the end time (such as 23:00–3:00), the range is treated as spanning midnight.<br>
  However, if you manually request a headline check or a ghost requests a mail check, a dialog will ask whether to connect.

### Clock synchronization

Specifies the SNTP/HTTP server used for NTP time sync.<br>
It also works without specifying a server, with \[RANDOM\] selected, so we recommend leaving it as is unless it does not work properly or you have another reason to change it.

- **SNTP server / HTTP server**<br>
  Select the type of server to use for NTP time sync.<br>
  Time sync using HTTP is not very accurate. Use it only when SNTP is unavailable, such as behind a firewall.
- **Automatically synchronize the clock**<br>
  Automatically synchronizes the clock at the specified interval. The interval is set in hours, from 1 to 999 hours. It is disabled by default, with an interval of 48 hours.<br>
  Automatic synchronization does not request elevation to administrator privileges, so no confirmation screen (UAC) appears. SSP adjusts the clock only when it has permission to do so (for example, when running as administrator). Otherwise, it only checks the difference from the server time and reports it to the ghost without changing the clock. A confirmation screen may appear when NTP time sync is requested from a menu or ghost. If automatic Windows time synchronization is enabled and the difference is within 60 seconds, SSP leaves the clock unchanged and lets Windows handle it. For details, see [About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき).

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark at the top right of the dialog does the same.
