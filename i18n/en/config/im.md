# Preferences: IM

This page explains the "IM" page of the dialog opened by selecting "Preferences" in the right-click menu's "Settings" submenu.

These are the settings for [SSP messenger](../functions/sspim/index.md). It uses IP Messenger-compatible communication to exchange messages with other SSP instances and IP Messenger users.<br>
The upper part of this page contains basic settings such as your name, while the lower part contains settings for IP Messenger-compatible communication.

## Settings

- **Name**<br>
  Enter the name you want to use in the messenger, such as your handle. This name appears in other users' lists.<br>
  Changes are sent to other users when you close this page.
- **Group**<br>
  The group name used in the messenger. You appear in this group in other users' lists.
- **Do not translate when using SSTP**<br>
  When playing received messages, bypass the ghost's internal text conversion mechanism, known as "translation", and play them as-is. This prevents the ghost from rewriting text written by a person.<br>
  This is on by default and normally does not need to be changed.
- **Clear message dialog after sending**<br>
  Clear the text entered in the message input box and any attachments after sending a message.
- **Use IP Messenger compatibility mode**<br>
  Turn this on to start receiving messages and enable SSP messenger. It is off by default.<br>
  If communication cannot start, for example because the port number is in use by another application, this setting turns off again.<br>
  While it is off, "Dial-up connection" and the broadcast destination input, add, delete, and list controls below are unavailable.
- **Port number**<br>
  The port number (UDP and TCP) used by IP Messenger. The default is 2425.<br>
  You normally do not need to change this. If you do, use the same number as the person you are communicating with. Changes take effect when you close this page.
- **Dial-up connection**<br>
  Use this if you want to use IP Messenger features in an environment where broadcasts cannot get through. Normally, you can leave this off as well.

### Specify broadcast/multicast/other destinations

Specify the IP addresses to which you want to send login and logout messages, among other things.<br>
These are usually addresses known as "broadcast addresses" or "multicast addresses", which allow messages to be sent to all machines in the same block (segment).

By default, 255.255.255.255 is set for IPv4, and FF02::1 is set for IPv6 where IPv6 is available. If these work, you do not need to change them.

To find someone on another network, such as one beyond a router, enter that network's broadcast address (such as 192.168.0.255) or the person's address and click "Add". Select an entry in the list and click "Delete" to remove it, or click "Restore defaults" to restore the default settings.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark at the top right of the dialog does the same.
