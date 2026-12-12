# SSP messenger: Add a recipient

People on the same network usually appear in the user list without being added manually. You only need to add a recipient yourself when you want to send a message to someone who cannot be found automatically.

## People who appear in the list automatically

When you start SSP messenger communication ("Use IP Messenger compatibility mode" under "[IM](../../config/im.md)" in Preferences), SSP announces its presence on the same network and retrieves a list of other users. This is how people using IP Messenger-compatible software appear in the list. You set your own name and group in the same "IM" settings.

If someone does not appear in the list, select "Register→Refresh information" from the menu. This announces your presence again and retrieves the user list anew. Responses may take a little while to arrive.

You may be able to find someone in a location that broadcasts cannot reach, such as beyond a router, by adding that location's address under "Specify broadcast/multicast/other destinations" in the "IM" settings.

"Edit recipient" and "Delete recipient" cannot be used for people found automatically.

## Registering a recipient by address

Select "Register→Add recipient" from the menu to open the following dialog.

![Add/edit recipient dialog (schematic)](../../assets/screenshots/functions/sspim/addto/dialog.svg)

- **Name**<br>
  The recipient's name as shown in the user list and on the tab.
- **Group name**<br>
  The name of the group used to organize the recipient in the user list. If left blank, the recipient is placed in "(Default)".
- **Address**<br>
  The recipient's IP address.
- **Port number**<br>
  The port number used by the recipient. The default is the standard port 2425; change it only if the recipient uses a different port. If left blank or set to 0, it becomes 2425.

Click "Add" to add the recipient to the list and open their tab. After that, you can send messages simply by selecting their name, without needing to remember their address.

## Editing and deleting recipients

You can edit or delete recipients you registered yourself later. **Right-click** the person in the user list or on their tab and select "Edit recipient" or "Delete recipient", or select the person and choose the same option from the "Register" menu. The edit dialog is the same as the add dialog, but the button says "Update". A confirmation dialog appears when you delete a recipient.

You cannot edit or delete people found automatically or people shown in gray (those who are currently unavailable and for whom only logs remain).

## "Register" menu options

The "Register" menu on the menu bar contains the same options as the right-click menu in the user list and on tabs. When you right-click a person, the action applies to that person. If you right-click an empty area, only "Add recipient" and "Refresh information" are available.

- **Add recipient**<br>
  Opens the dialog described above.
- **Edit recipient**<br>
  Edits the name, group name, address, and port number of a recipient you registered yourself.
- **Delete recipient**<br>
  Deletes a recipient you registered yourself.
- **Refresh information**<br>
  Announces your presence again and retrieves the user list anew.
- **Clear log**<br>
  Clears the log for the selected person. People shown in gray remain in the list because they have logs. Clearing the log also removes them from the list.
