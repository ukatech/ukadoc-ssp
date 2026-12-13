# Preferences: Connection (2)

This page explains the "Connection (2)" page of the dialog opened by selecting "Preferences" in the "Options" submenu of the right-click menu.

On this page, you can configure network connection settings.

## Settings

### headline

- **Check automatically**<br>
  Turn this on to perform headline checks automatically at regular intervals. The interval is in minutes and can be set from 1 to 9999 minutes. You can enter an interval only when this option is checked.
- **Update automatic check starting position when running a headline manually**<br>
  Sets the next headline to be checked automatically to the one immediately below the headline run manually.<br>
  If this option is off, headlines are checked in order from the top each time.
- **Specify sound to play on update**<br>
  Specify the sound to play when a headline check finds an update.

### SSTP communication

Configure the ports SSP uses to receive SSTP.<br>
Ports in the list with at least one of IPv4 or IPv6 enabled are used to listen for SSTP.<br>
By default, ports 9801 and 9821 are set to Local for both IPv4 and IPv6 (accessible only from this PC), and port 11000 is disabled.

The left column of the list shows the port number, and the right column shows its status. The status contains the following information.

- The receive setting type (Local, Global, or Custom). Disabled ports are shown as "Disabled".
- If listening fails, the reason appears after "Error:" (or "Partial:" if only part of the operation failed). Reasons include "invalid address" (the address format is incorrect), "port in use" (the port is being used elsewhere), "address not available" (the address is not present on this PC), and "no address in range" (no address falls within the range).
- The IP versions used for listening (such as `[IPv4+IPv6]`) and, for Custom, the specified address.

The icon on the far left differs by receive setting type (Global, Local, or Custom) and also indicates whether listening succeeded, partially succeeded, or failed. Disabled ports have a dedicated icon.

- **Add...**<br>
  Adds a port. Opens the [SSTP port settings](#sstpポートの設定) dialog.
- **Delete**<br>
  Deletes the port selected in the list.
- **Edit...**<br>
  Changes the settings of the port selected in the list. You can also double-click a port in the list.
- **Right-click**→**Retry Listen**<br>
  This menu appears when you right-click a port in the list. It retries listening on that port.<br>
  Use this to retry a port that failed to listen, or to refresh the listening addresses for a port specified by a range (CIDR) after this PC's address changes, such as through DHCP.

When SSP is launched with the `--sstp-listen` startup option, the list is read-only and ports cannot be added, deleted, or edited (only Retry Listen is available).

!!! tip "ヒント"
    If you select Global or specify a non-Local address with Custom, SSP will also accept SSTP from other PCs. Use these settings only on trusted networks.<br>
    Starting with 2.9.40, HTTP requests accepted on the same port as SSTP (all paths, including the test page, MCP, and POST requests to `/api/sstp/v1` for SSTP over HTTP) on Global ports are allowed only from this PC (`127.0.0.1` and `::1`) and the LAN (within the network ranges assigned to this PC's network adapters, including `fe80::/10` and `169.254.0.0/16` on the same link). Requests from other sources (the Internet) receive a `403` response. Custom ports follow the specified address settings and do not restrict connection sources. Normal SSTP (without HTTP) is not subject to this restriction.

- **Log SSTP**<br>
  Writes scripts and event details received through SSTP communication to a file named `log\SSTP.log`.<br>
  Some ghosts use this log to change their talk, so turn this on if needed.<br>
  Clicking this opens a screen where you can specify the maximum log size in KB. Enter the desired maximum size.
- **Make ghosts that are not running appear to be running**<br>
  Writes information to a specific area for other SSTP-compatible software, making ghosts that are not running appear to be running.<br>
  Without this setting, "Play with the specified ghost whenever possible" may not work.<br>
  You can change this checkbox only when "Play with the specified ghost whenever possible" is selected under "Start ghost".
- **Do not block SSTP with choices**<br>
  Normally, when SSTP with choices is received, other SSTP messages are not played until a choice is selected, so that the selected choice can be sent back to the sender.<br>
  This is a limitation of the specification, but you can turn this on to change the behavior if blocking on choices is a problem, such as when playing SSTP Bottle messages.<br>
  Be aware, however, that tools that expect a choice to be returned will not work in this case.
- **Completely disable SSTP filtering within ghosts**<br>
  Some ghosts are configured to block all external SSTP or ignore SSTP that does not meet certain criteria, and may therefore not speak SSTP messages.<br>
  Turning this on disables all such filtering, but it also overrides the author's intention to prevent the character from acting out of character. Consider this carefully before enabling it.
- **Start ghost**<br>
  Specifies what to do when an SSTP message requests that a particular ghost be started.<br>
  Normally, a ghost is started only when it is specified in the SSTP `Ghost` header and a script is passed in the `Script` header \[Messenger (SSTP/1.5) only\]. This name is a remnant of an older term and is unrelated to SSP messenger.<br>
  The three options are "Never start", "Messenger (SSTP/1.5) only", and "Play with the specified ghost whenever possible (IfGhost)".<br>
  "Never start" is strongly recommended for less powerful machines.<br>
  On more capable machines, selecting "Play with the specified ghost whenever possible" makes things livelier (but also less stable). In this case, ghosts are also started when specified by the `IfGhost` header, among other methods.
- **Action after starting**<br>
  Specifies when to close ghosts temporarily started by the setting above. Choose from "Close when the balloon closes", "Keep running", and "Specify seconds...".<br>
  This cannot be selected when "Start ghost" is set to "Never start". The same applies to "Maximum number of temporarily started ghosts" and "Minimum interval between temporary ghost starts" below.
- **Maximum number of temporarily started ghosts**<br>
  Specifies the maximum number of ghosts temporarily started via SSTP. 0 means unlimited.<br>
  If this number is exceeded, ghosts are closed in the order they were started, oldest first.
- **Minimum interval between temporary ghost starts**<br>
  Specifies the interval between starting ghosts temporarily via SSTP.<br>
  If many requests arrive at once, requests received before the specified number of seconds has elapsed since the previous request will receive a 409 Conflict response, and the ghost will not be started.<br>
  This setting applies only when a ghost needs to be started temporarily. Otherwise, requests are accepted immediately.

### SSTP port settings

This dialog opens when you select “Add...” or “Edit...” under SSTP communication. Configure the following settings for each port.

- **Port number**<br>
  The port number to listen on. Specify a number from 1 to 65535.<br>
  You cannot use the same number as another port.<br>
  In 2.9.39 and earlier, two custom ports could use the same number if their specified addresses did not overlap. In 2.9.40 and later, even custom ports cannot share a number (because custom ports also listen on loopback, as described below). If an older configuration contains multiple custom ports with the same number, only the first one listed is loaded.
- **IPv4・IPv6**<br>
  The IP versions to listen on. If you clear both checkboxes, the port is disabled and does not listen.
- **Accept connections from**<br>
  Select where to accept SSTP connections from.

  - **Local (this PC only)**<br>
    Accepts SSTP connections only from this PC (127.0.0.1 and ::1). This is the default.
  - **Global (allow all)**<br>
    Listens on all addresses. Also accepts SSTP connections from other PCs.
  - **Custom**<br>
    Listens on the specified addresses. You can enter addresses in the field below only when Custom is selected.<br>
    In 2.9.40 and later, if the address field does not include loopback (`127.0.0.1` and `::1`), SSP also automatically listens on loopback for each checked IP version, IPv4 or IPv6 (these addresses are not shown in the field, and you do not need to add them). This allows connections from your own PC using `localhost`. Nothing is added if the specified addresses already include loopback, as with `0.0.0.0`, `::`, or `127.0.0.0/8`.

    - Specify numeric addresses (hostnames cannot be used). You can specify multiple addresses separated by commas. Example: `192.168.0.5, ::1`
    - You can also specify a range (CIDR), such as `192.168.192.0/24`. When you specify a range, SSP listens on all addresses currently assigned to this PC that fall within it. Even if the address changes in a DHCP environment, specifying a range lets SSP listen on the new address simply by restarting SSP or selecting “Retry Listen” from the list's right-click menu.<br>
      `127.0.0.0/8` is a loopback range. A prefix length equal to the address maximum (32 for IPv4, 128 for IPv6) is equivalent to a single address.
    - An address is used only if its IP version (IPv4 or IPv6) is checked. For example, an IPv4 address is not used unless IPv4 is checked.
    - Settings are saved even if you specify an incorrectly formatted address, an address not assigned to this PC, or a range containing none of this PC's addresses. In that case, listening fails and an error appears in the list. If the format is incorrect, SSP does not listen on any address, including loopback.
    - If none of the specified addresses can be used (for example, because they do not match the checked IP versions), SSP listens only on loopback, and the list displays “Partial: no usable protocol”.
- **This PC's networks**<br>
  This read-only field appears below the custom address field. It displays the networks of addresses currently assigned to this PC as comma-separated CIDR ranges, such as `192.168.192.0/24, 2001:db8:1::/64`. If the prefix length is unknown, only the address is displayed.<br>
  You can select and copy the contents and paste them directly into the address field.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark in the upper-right corner of the dialog does the same.
