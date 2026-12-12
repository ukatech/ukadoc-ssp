# Settings: Connection (2)

This page explains the Connection (2) page of the dialog opened by selecting Preferences from the Settings submenu of the right-click menu.

This page lets you configure network connection settings.

## Settings

### Headline

- **Check automatically**<br>
  Turn this on to automatically check headlines at regular intervals. You can set the interval in minutes.
- **Update the automatic check starting position when a headline is run manually**<br>
  When automatic checking is enabled, this sets the next headline to check to the one immediately below the headline run manually.<br>
  When this option is off, headlines are checked in order from the top each time.
- **Specify a sound to play on update**<br>
  Specify the sound to play when a headline check finds an update.

### SSTP communication

Set the ports SSP uses to receive SSTP.<br>
Ports in the list with at least one of IPv4 or IPv6 enabled are used to listen for SSTP.<br>
By default, ports 9801 and 9821 are set to Local for both IPv4 and IPv6 (accessible only from this PC), and port 11000 is disabled.

The left column of the list shows the port number, and the right column shows its status. The status includes the following:

- The reception type (Local, Global, or Custom). Disabled ports are shown as “Disabled”.
- If listening fails, “Error:” (or “Partial:” if only some addresses fail) is followed by the reason. Reasons include “invalid address” (the address format is invalid), “port in use” (the port is being used elsewhere), “address not available” (the address is not on this PC), and “no address in range” (no address falls within the range).
- The IP versions being listened on (such as `[IPv4+IPv6]`) and, for Custom, the specified addresses.

The icon at the far left varies by reception type (Global, Local, or Custom) and whether listening succeeded, partially succeeded, or failed. Disabled ports have their own icon.

- **Add...**<br>
  Add a port. The [SSTP port settings](#sstpポートの設定) dialog opens.
- **Delete**<br>
  Delete the port selected in the list.
- **Edit...**<br>
  Change the settings of the port selected in the list. You can also double-click a port in the list.
- **Right-click**→**Retry Listen**<br>
  This option appears in the menu when you right-click a port in the list. It retries listening on that port.<br>
  Use it to retry a port that failed to listen, or to refresh the addresses listened on by a port specified using a range (CIDR) after this PC's address changes, such as through DHCP.

When SSP is started with the `--sstp-listen` startup option, the list is read-only: you cannot add, delete, or edit ports (only Retry Listen is available).

!!! tip "ヒント"
    Selecting Global or specifying a non-Local address with Custom also allows SSTP from other PCs. Use these settings only on trusted networks.<br>
    Since 2.9.40, HTTP requests accepted on the same port as SSTP (all paths, including the test page, MCP, and POST requests to `/api/sstp/v1` for SSTP over HTTP) on Global ports are allowed only from your PC (`127.0.0.1` and `::1`) and the LAN (within the network ranges assigned to this PC's network adapters, including `fe80::/10` and `169.254.0.0/16` on the same link). Requests from other sources (on the internet) receive `403`. Custom ports follow the specified address settings and do not restrict request sources. Ordinary SSTP (without HTTP) is not subject to this restriction.

- **Log SSTP**<br>
  Write scripts and events received through SSTP communication to a file named `log\SSTP.log`.<br>
  Some ghosts use this log to change what they say, so turn it on as needed.<br>
  Click this option to open a screen where you can enter the maximum log size in KB.
- **Make inactive ghosts appear active**<br>
  Write information to a specific area so that other SSTP-compatible software sees inactive ghosts as if they were running.<br>
  Without this setting, “Play with the specified ghost whenever possible” may not work.
- **Do not block on SSTP with choices**<br>
  Normally, when an SSTP message with choices is received, other SSTP messages are not played until a choice is selected, so that the selected choice can be sent back to the sender.<br>
  This is a limitation of the specification, but you can change this behavior by turning on this option when blocking on choices is inconvenient (for example, when playing SSTP Bottle).<br>
  Note, however, that tools that expect a choice to be returned will not work in this case, so use this option with care.
- **Completely disable SSTP filtering within ghosts**<br>
  Some ghosts are configured to block all external SSTP or ignore SSTP that does not meet certain criteria, and may not speak the received SSTP content.<br>
  Turning this option on disables all such filtering, but it overrides the author's intention to keep the character in character, so consider carefully before enabling it.
- **Launch ghosts**<br>
  Specify what happens when an SSTP message instructs SSP to launch a specific ghost.<br>
  Normally, a ghost is launched only when it is specified in the SSTP `Ghost` header and a script is provided in the `Script` header \[Messenger (SSTP/1.5) only\]. This name is a holdover from older terminology and is unrelated to SSP messenger.<br>
  For less powerful machines, “Never launch” is strongly recommended.<br>
  On more capable machines, selecting “Play with the specified ghost whenever possible” makes things livelier (but also less stable). In this case, ghosts are also launched when specified by the `IfGhost` header and similar means.
- **Action after launch**<br>
  Specify when to close ghosts temporarily launched by the setting above.
- **Maximum number of temporarily launched ghosts**<br>
  Specify the maximum number of ghosts that can be temporarily launched via SSTP.<br>
  If this number is exceeded, previously launched ghosts are closed in order, starting with the oldest.
- **Minimum interval between temporary ghost launches**<br>
  Specify the interval between ghost launches via SSTP.<br>
  If many requests arrive at once, requests received before the specified number of seconds has elapsed since the previous request return 409 Conflict without launching a ghost.<br>
  This setting applies only when a ghost needs to be temporarily launched. If no launch is necessary, the request is accepted immediately.

### SSTP port settings

This dialog opens when you select “Add...” or “Edit...” under SSTP communication. Configure the following items for each port.

- **Port number**<br>
  The port number to listen on. Specify a number from 1 to 65535.<br>
  You cannot use the same number as another port.<br>
  In 2.9.39 and earlier, ports could share a number if both were custom and their specified addresses did not overlap. In 2.9.40 and later, even custom ports cannot share a number (because custom ports also listen on loopback, as described below). If a previous configuration contains multiple custom ports with the same number, only the first one listed is loaded.
- **IPv4・IPv6**<br>
  The IP versions to listen on. If you clear both checkboxes, the port is disabled and does not listen.
- **Reception settings**<br>
  Choose where to accept SSTP from.

  - **Local (this PC only)**<br>
    Accepts SSTP only from this PC (127.0.0.1 and ::1). This is the default.
  - **Global (allow all)**<br>
    Listens on all addresses. Also accepts SSTP from other PCs.
  - **Custom**<br>
    Listens on the specified addresses. You can enter addresses in the field below only when Custom is selected.<br>
    In 2.9.40 and later, if the address field does not include loopback (`127.0.0.1` and `::1`), SSP also automatically listens on loopback for each checked IP version (IPv4 or IPv6). These addresses do not appear in the field, and you do not need to add them. This allows connections from your PC via `localhost`. If a specification already includes loopback, such as `0.0.0.0`, `::`, or `127.0.0.0/8`, nothing is added.

    - Specify numeric addresses (hostnames cannot be used). You can specify multiple addresses separated by commas. Example: `192.168.0.5, ::1`
    - You can also specify a range (CIDR), such as `192.168.192.0/24`. When you specify a range, SSP listens on all addresses currently assigned to this PC that fall within that range. Even if addresses change through DHCP, specifying a range lets SSP listen on the new addresses after you restart SSP or right-click the list and select “Retry Listen” to listen again.<br>
      `127.0.0.0/8` is a loopback range. When the prefix length is the maximum for the address (32 for IPv4, 128 for IPv6), it is equivalent to a single address.
    - An address is used only if the checkbox for its version (IPv4 or IPv6) is selected. For example, an IPv4 address is not used unless IPv4 is checked.
    - The settings are saved even if you specify a malformed address, an address not present on this PC, or a range that contains none of this PC’s addresses. In that case, listening fails and an error appears in the list. If the format is invalid, SSP does not listen on any address, including loopback.
    - If none of the specified addresses are used (for example, because they do not match the checked versions), SSP listens only on loopback, and the list displays “Partial: no usable protocol”.
- **This PC’s networks**<br>
  This is a read-only field below the custom address field. It displays the networks of addresses currently assigned to this PC as comma-separated CIDR entries, such as `192.168.192.0/24, 2001:db8:1::/64`. If a prefix length is unknown, only the address is displayed.<br>
  You can select and copy the entries and paste them directly into the address field.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark at the top right of the dialog does the same.
