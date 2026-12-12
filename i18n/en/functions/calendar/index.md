# Calendar

Use the Calendar to register events and anniversaries for ghosts to announce. As with typical scheduling software, you can manage events by date.<br>
Open it from the right-click menu under “[Utilities](../index.md#カレンダー)→Calendar”. The shortcut is **Ctrl - D**.

## Basic operations

- **Select a date**<br>
  **Click** a date to select it. You can also use the **arrow keys**.
- **Edit events**<br>
  **Double-click** the selected date or press **Enter** to open the [schedule editor](schedule.md) for that day.
- **Change months**<br>
  Use the **PageUp** and **PageDown** keys or the mouse **wheel** to move to the previous or next month. Hold down **Ctrl** to move 12 months at a time. Depending on the skin, you can also click the previous or next month area.
- **Select a year or month**<br>
  **Click** the year or month in the Calendar to display a list. You can select a year within 5 years of the selected year (from 1970 to 2094), or a month from January to December.
- **Open the menu**<br>
  **Right-click** the Calendar to open its [menu](menu.md).
- **Move and close**<br>
  You can **drag** the Calendar to move it. It snaps to the edge of the screen when moved near it. Its position is saved for the next time you open it. Press **Esc** to close it.

Sundays and public holidays use the appearance defined for holidays by the skin. Saturdays use the appearance defined for Saturdays, if the skin provides one.<br>
Public holidays are loaded from the holiday list (`holidays.txt`) in the language folder. If a country-specific list such as `holidays-JP.txt` is available for your computer's regional settings, it takes priority.

## Types of events

Events displayed in the Calendar come from three sources.

- **Your events**<br>
  These are events registered in the [schedule editor](schedule.md). They are saved as an iCalendar file at `data\schedule\schedule.ics` in the SSP folder.
- **Events registered by ghosts**<br>
  These are events registered by ghosts using `\![execute,schedule-add]`. They are saved separately from your events in `data\schedule\ghost\schedule.ics` and shared by all ghosts. You can view them in the Calendar, but you cannot edit them. To delete them all at once, use “[Delete all](menu.md#すべて削除)→Events registered by ghosts” in the menu.
- **Schedule sensor events**<br>
  These are events retrieved from the internet. You can view them in the Calendar, but you cannot edit them. For details, see “Schedule sensor” below.

## Ghost announcements

Ghosts announce events at the following times. Events are not announced when no ghost is running.

- **From the menu**<br>
  Select “Read events” to hear the events for the selected day, or “Today's events” to hear today's events.
- **When an event is about to start**<br>
  By default, events are announced 5 minutes before they start (you can change this under “[Advanced settings](../../config/advanced.md#各項目の解説)” in Preferences). If an event has a specified notification time, as may be the case with events registered by a Schedule sensor or a ghost, that time is used instead. Events without a specified time are announced at around 23:55 the previous day (when the notification time is 5 minutes).<br>
  This applies to events today and tomorrow.
- **When you hover the mouse pointer over a mark below a date**<br>
  Hold the pointer over a mark indicating an event type for about 1 second to hear the event announced. Both past and upcoming events are announced.

On its own, this is much like an ordinary scheduler, but ghosts that support Calendar events react according to the event type. For example, a ghost might look worried if the type is “Deadline”.<br>
If the ghost does not support these events, SSP announces them instead. When you hover over a mark, it uses the event's Sakura Script. If there is no Sakura Script, it uses the title and details. When an event is about to start, it announces the title and details, then plays the Sakura Script if one is present.

!!! tip "ヒント"

    Even if a notification sound is specified for an event, it will not play when the ghost handles the event notification itself.

## Schedule sensor

A “Schedule sensor” is a component that retrieves events from an online calendar in iCalendar format. UKADOC also calls it a “calendar plugin”. When you install a sensor, events from its source appear in the Calendar.

- You can manually update a sensor by selecting it under “Schedule sensor” in the Calendar menu. A dialog may ask for permission to connect to the network.
- All installed sensors are also updated automatically shortly after startup and every 30 minutes thereafter. They are not updated automatically when SSP is started in read-only mode (`--option readonly`).
- Each update completely replaces the previously retrieved events. They are kept separate from your events and can be viewed in the Calendar, but not edited.
- Sakura Script included in events retrieved from sensors is played under the same rules as scripts received from external sources.
- You can view the list of installed sensors by selecting the “Schedule sensor” type in Explorer.

For details about each sensor's features, see its documentation.<br>
The former feature for submitting schedules has been discontinued.

## Calendar skins

You can change the Calendar's appearance by switching skins. Layouts vary greatly between skins, but the features remain the same. You can switch skins under “Skin” in the menu and view installed skins by selecting the “Calendar skin” type in Explorer.<br>
You can change the size under “Display scale” in the menu and the transparency under “[Display](../../config/disp.md)” in Preferences.

Specifications for Calendar events and Sakura Script for ghost authors are available in [UKADOC](http://ssp.shillest.net/ukadoc/manual/index.html).
