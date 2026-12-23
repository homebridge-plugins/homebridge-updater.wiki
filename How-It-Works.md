# How It Works

This page explains when the plugin checks for updates and what the sensors report.

## When checks happen

- **On startup** — the first check runs 10 seconds after Homebridge starts (configurable with the `initialCheckDelay` setting).
- **Every hour** — a check runs at 5 minutes past each hour (for example 09:05, 10:05, 11:05), using your Homebridge server's timezone.

## What a check does

- The plugin asks the Homebridge UI for the list of installed plugins and compares installed versions against the latest available versions.
- Depending on your settings it can also check for Homebridge itself, Homebridge UI, Node.js, npm and Docker image updates.
- If any enabled source has an update available, the main sensor trips (whichever **Sensor Type** you chose: motion, contact, occupancy, humidity, light, air quality, leak, smoke, carbon dioxide or carbon monoxide).
- The separate failure sensor trips when an update check fails, or when an automatic update or restart fails.

## Automatic update windows

If you use automatic updates, you can limit them to certain days and times. For example, only between 03:00 and 05:00 on Sundays. This needs plugin version v3.2.0 or later.

1. Open the plugin's **Settings** page and find the **Update windows** editor.
2. Turn on the restriction.
3. Click **Add window**, choose the days, and enter the start and end times.
4. Click **Save**.

Good to know:

- **Checks still run every hour.** Outside a window, an available update still trips the sensor, but it is not installed.
- **Opening a window does not start a check.** Choose a window that includes 5 minutes past an hour, such as 03:00 to 05:00.
- Times use the timezone of your Homebridge server, or of the container if you use Docker.
- A window can pass midnight. A Friday window from 23:00 to 02:00 ends on Saturday morning.
- An update that has already started can finish after the window closes.
- If you turn on the restriction but add no windows, nothing is installed automatically and the failure sensor trips.
- A window does not turn on automatic updates by itself. You still choose what to update in the plugin settings.

See [[Configuration]] for the setting names.

## Logging

- The **first check of each day** logs its findings at the normal (info) level, so you get one daily summary in your log.
- Later checks the same day log at debug level, unless something *new* is found — a newly available update is always logged at info level.
- The "first check of the day" marker resets at midnight.

## Credits

- Thanks to @JurgenLB for first documenting the check schedule ([#266](https://github.com/homebridge-plugins/homebridge-updater/pull/266)).
