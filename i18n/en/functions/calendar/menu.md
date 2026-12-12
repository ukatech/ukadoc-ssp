# Calendar: Menu

This menu appears when you **right-click** the calendar.<br>
The functions of each menu item are described below.

## Schedule editing

Edit the [schedule](schedule.md) for the selected day, just as when you **double-click** the calendar.

## Read events

The ghost reads the list of events for the selected day aloud.

## Today's events

Reads today's list of events aloud, regardless of the selected day.

!!! tip "ヒント"

    “Read events”, “Today's events”, and “Schedule sensor” cannot be selected unless a ghost is running.<br>
    If you select “Read events” or “Today's events” on a day with no events, a sound plays instead of anything being read aloud.

## Delete all

Delete registered events in bulk.<br>
Be careful: they are deleted immediately **without confirmation**. The items below delete your own events, while the last item deletes ghost-registered events. Events retrieved from a Schedule sensor cannot be deleted.

- **This day**<br>
  Deletes events on the selected day. For recurring events, the entire series is deleted, not just the occurrence on that day.
- **This month**<br>
  Deletes events that start in the selected month. Recurring events are not deleted.
- **This year**<br>
  Deletes events that start in the selected year. Recurring events are not deleted.
- **All before this day**<br>
  Deletes all events that ended before the 1st of the month containing the selected day. The cutoff is the beginning of the month, not the selected day. Recurring events are not deleted.
- **Ghost-registered events**<br>
  Deletes all events registered by ghosts, without specifying a month or day.

## Previous month, Next month, and This month

“Previous month” displays the previous month, “Next month” displays the next month, and “This month” returns to the current month.<br>
You can also move between months using **PageUp** and **PageDown** on the keyboard or the mouse wheel.

## Display

You can set the calendar to appear in front of other windows or always appear in the center of the screen. The checked state of both settings is retained the next time you start it.

- **Always on top**<br>
  Keeps the calendar from being hidden behind normal windows.
- **Always center on screen**<br>
  Always displays the calendar in the center of the screen when opened.

## Scale

Change the size of the calendar. Select a preset scale or specify a custom scale under “Other scale”.

## Skin

Select the calendar's appearance.<br>
Installing multiple skins gives you more options to choose from, just like selecting a ghost or shell.

## Schedule sensor

Retrieve events from the selected sensor immediately.<br>
Installing multiple sensors also gives you more options to choose from here.<br>
The retrieved events completely replace the sensor's previous events and are kept separate from your own events. Sensors are also updated automatically every 30 minutes, so there is usually no need to retrieve events manually.<br>
If a dialog asks for permission to connect to the network, allow it to retrieve the events.

## Close

Close the calendar. You can also press **Esc** to close it.
