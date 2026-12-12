# Options: IM

This page explains the "IM" page of the dialog opened by selecting "Preferences" from the "Options" submenu of the right-click menu.

These are the settings for [SSP messenger](../functions/sspim/index.md). It exchanges messages with other SSP instances and IP Messenger using IP Messenger-compatible communication.<br>
The upper part of this page contains basic settings such as your name, while the lower part contains settings for IP Messenger-compatible communication.

## Settings

- **Name**<br>
  Enter the name you want to use in the messenger, such as your handle. Other users will see this name in their user lists.<br>
  Changes are communicated to other users when you close this page.
- **Group**<br>
  Enter the group name to use in the messenger. Other users will see you in this group in their user lists.
- **Do not translate when using SSTP**<br>
  When playing received messages, bypasses the ghost's internal text conversion mechanism, called "translate", and plays them as is. This prevents the ghost from rewriting text written by a person.<br>
  This is on by default and normally does not need to be changed.
- **Clear message dialog after sending**<br>
  Clears the text and attachments from the message input area after sending a message.
- **Use IP Messenger compatibility mode**<br>
  When enabled, SSP starts receiving messages and SSP messenger becomes available. This is off by default.<br>
  If communication cannot be started, for example because another application is using the port number, the setting reverts to off even if you turn it on.<br>
  While this is off, "Dial-up connection" and the broadcast destination input, Add and Delete buttons, and list below are unavailable.
- **Port number**<br>
  Sets the port number (UDP and TCP) used by IP Messenger. The default is 2425.<br>
  You normally do not need to change this. If you do, use the same number as the person you are communicating with. Changes take effect when you close this page.
- **Dial-up connection**<br>
  Configure this if you want to use IP Messenger features in an environment where broadcasts do not go through. Normally, you can leave this off as well.

### Broadcast/multicast/other destination addresses

Specify the IP addresses to which you want to send login and logout messages and so on.<br>
Normally, specify an address called a "broadcast address" or "multicast address", which can send messages to all machines in the same block (segment).

By default, 255.255.255.255 is set for IPv4, and FF02::1 is set for IPv6 where IPv6 is available. If these work, there is no need to change them.

To find someone on another network, such as one beyond a router, enter that network's broadcast address (such as 192.168.0.255) or the other person's address and click "Add". To remove an address, select it in the list and click "Delete". Click "Restore defaults" to restore the default settings.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" button at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" button at the top right of the dialog does the same.
