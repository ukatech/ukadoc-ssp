# Preferences: Connection (2)

This page describes the Connection (2) page of the Preferences dialog, which you can open from the Options submenu of the right-click menu.

Use this page to configure network connection settings.

## Settings

### Headline

- **Check automatically**<br>
  Turn this on to check headlines automatically at regular intervals. You can set the interval in minutes.
- **Update the automatic check starting position when manually running a headline**<br>
  Sets the next headline to be checked automatically to the one immediately below the headline you ran manually.<br>
  When this is off, headlines are checked in order from the top each time.
- **Specify a sound to play on update**<br>
  Specifies the sound to play when a headline check finds an update.

### SSTP communication

Configure the ports SSP uses to receive SSTP.<br>
Ports in the list with at least one of IPv4 or IPv6 enabled are used to listen for SSTP.<br>
By default, ports 9801 and 9821 are set to Local (accessible only from this PC) for both IPv4 and IPv6, and port 11000 is disabled.

The left column of the list shows port numbers, and the right column shows their status. The status includes the following:

- The reception mode (Local, Global, or Custom). Disabled ports are shown as “Disabled”.
- If listening fails, “Error:” is shown (or “Partial:” if only some addresses failed), followed by the reason. Reasons include “invalid address” (the address format is incorrect), “port in use” (the port is being used elsewhere), “address not available” (the address is not present on this PC), and “no address in range” (no address falls within the range).
- The IP versions being listened on (such as `[IPv4+IPv6]`) and, for Custom, the specified addresses.

The icon on the left differs by reception mode (Global, Local, or Custom) and by whether listening succeeded, partially succeeded, or failed. Disabled ports have a separate icon.

- **Add...**<br>
  Adds a port. The [SSTP port settings](#sstpポートの設定) dialog opens.
- **Delete**<br>
  Deletes the port selected in the list.
- **Edit...**<br>
  Changes the settings for the port selected in the list. You can also double-click a port in the list.
- **Right-click**→**Retry Listen**<br>
  This menu appears when you right-click a port in the list. It retries listening on that port.<br>
  Use it to retry a port that failed to listen, or to refresh the addresses used by a port specified with a range (CIDR) after this PC's address changes, such as through DHCP.

When SSP is started with the `--sstp-listen` startup option, the list is read-only, and you cannot add, delete, or edit ports (only Retry Listen is available).

!!! tip "ヒント"
    If you select Global or specify a non-Local address with Custom, SSP will also accept SSTP from other PCs. Use these settings only on a trusted network.<br>
    Starting with 2.9.40, HTTP requests accepted on the same port as SSTP (all paths, including the test page, MCP, and POST requests to `/api/sstp/v1` for SSTP over HTTP) on Global ports are allowed only from this PC (`127.0.0.1` and `::1`) and the LAN (within the network ranges assigned to this PC's network adapters, including `fe80::/10` and `169.254.0.0/16` on the same link). Requests from other sources (on the internet) receive `403`. Custom ports follow the specified address settings and do not restrict connection sources. Ordinary SSTP (without HTTP) is not subject to this restriction.

- **Log SSTP**<br>
  Writes scripts and event details received through SSTP communication to a file named `log\SSTP.log`.<br>
  Some ghosts use this log to change what they say, so turn this on if needed.<br>
  Clicking this opens a screen where you can specify the maximum log size in KB. Enter the desired maximum size.
- **Make ghosts that are not running appear to be running**<br>
  Writes information to a specific area so that other SSTP-compatible software sees ghosts that are not running as if they were running.<br>
  If this setting is off, “Play with the specified ghost whenever possible” may not work.
- **Do not block SSTP with choices**<br>
  Normally, when SSTP with choices is received, other SSTP messages are not played until a choice is selected, so that the selected choice can be returned to the sender.<br>
  This is a limitation of the specification, but you can turn this on to change the behavior if blocking on choices is inconvenient (for example, when playing SSTP Bottle messages).<br>
  Note, however, that tools that expect a choice to be returned will not work, so use this setting with care.
- **Completely disable SSTP filtering within ghosts**<br>
  Some ghosts are configured to block external SSTP entirely or ignore SSTP without specific parameters, and may therefore not speak SSTP messages.<br>
  Turning this on disables all such filters, but it overrides the author's intention to keep the character in character, so consider it carefully before enabling it.
- **Start ghosts**<br>
  Specifies what happens when an SSTP message requests that a particular ghost be started.<br>
  Normally, ghosts are started only when a ghost is specified in the SSTP `Ghost` header and a script is provided in the `Script` header \[Messenger (SSTP/1.5) only\]. This name is a holdover from the old terminology and is unrelated to SSP messenger.<br>
  On less powerful machines, “Do not start any ghosts” is strongly recommended.<br>
  On more capable machines, selecting “Play with the specified ghost whenever possible” makes things livelier (but also less stable). In this case, ghosts are also started when specified by headers such as `IfGhost`.
- **Action after startup**<br>
  Specifies when to close ghosts temporarily started by the setting above.
- **Maximum number of temporarily started ghosts**<br>
  Specifies the maximum number of ghosts to start temporarily via SSTP.<br>
  If this number is exceeded, ghosts are closed in the order they were started, oldest first.
- **Minimum interval between temporary ghost startups**<br>
  Specifies the interval between starting ghosts temporarily via SSTP.<br>
  If a large number of requests arrive at once, a request received before the specified number of seconds has elapsed since the previous request returns 409 Conflict and does not start a ghost.<br>
  This setting applies only when a ghost needs to be started temporarily. Otherwise, requests are accepted immediately.

### SSTP port settings

This dialog opens when you select “Add...” or “Edit...” under SSTP communication. Configure the following settings for each port.

- **Port number**<br>
  The port number to listen on. Specify a number from 1 to 65535.<br>
  You cannot use the same number as another port.<br>
  In 2.9.39 and earlier, ports could share a number if both were Custom and their specified addresses did not overlap. In 2.9.40 and later, even Custom ports cannot share a number (because Custom also listens on loopback, as described below). If an earlier configuration contains multiple Custom ports with the same number, only the first one listed is loaded.
- **IPv4・IPv6**<br>
  The IP versions to listen on. If you clear both checkboxes, the port is disabled and does not listen.
- **Receiving options**<br>
  Choose where to accept SSTP from.

  - **Local (this PC only)**<br>
    Accepts SSTP only from this PC (127.0.0.1 and ::1). This is the default.
  - **Global (allow all)**<br>
    Listens on all addresses. Also accepts SSTP from other PCs.
  - **Custom**<br>
    Listens on the specified addresses. You can enter addresses in the field below only when Custom is selected.<br>
    In 2.9.40 and later, if the address field does not include loopback (`127.0.0.1` and `::1`), SSP also automatically listens on loopback for the checked IP versions (IPv4 and IPv6). These addresses are not shown in the field, and you do not need to add them. This allows SSTP sent to `localhost` from your PC to be received. Nothing is added when the specification already includes loopback, as with `0.0.0.0`, `::`, or `127.0.0.0/8`.

    - Specify numeric addresses (hostnames cannot be used). You can specify multiple addresses separated by commas. Example: `192.168.0.5, ::1`
    - You can also specify a range (CIDR), such as `192.168.192.0/24`. When you specify a range, SSP listens on all addresses currently assigned to this PC that fall within that range. Even in environments where addresses change through DHCP, specifying a range lets SSP listen on the new addresses by simply restarting SSP or selecting “Retry Listen” from the list's right-click menu to listen again.<br>
      `127.0.0.0/8` is a loopback range. When the prefix length is the maximum for the address (32 for IPv4, 128 for IPv6), it is equivalent to a single address.
    - A specified address is used only when the checkbox for its version (IPv4 or IPv6) is selected. For example, an IPv4 address is not used unless IPv4 is checked.
    - The settings are saved even if you specify an incorrectly formatted address, an address not present on this PC, or a range that contains none of this PC's addresses. In that case, listening fails and an error appears in the list. If the format is incorrect, SSP does not listen on any address, including loopback.
    - If none of the specified addresses are used (for example, because they do not match the checked versions), SSP listens only on loopback, and the list displays “Partial: no usable protocol”.
- **This PC's networks**<br>
  This is a read-only field below the Custom address field. It displays the networks of addresses currently assigned to this PC as comma-separated CIDR entries, such as `192.168.192.0/24, 2001:db8:1::/64`. When the prefix length is unknown, only the address is displayed.<br>
  You can select and copy these entries, then paste them directly into the address field.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark at the top right of the dialog does the same.
