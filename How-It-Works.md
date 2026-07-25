# How It Works

This page explains when the plugin checks for updates and what the sensors report.

## When checks happen

- **On startup** — the first check runs 10 seconds after Homebridge starts (configurable with the `initialCheckDelay` setting).
- **Every hour** — a check runs at 5 minutes past each hour (for example 09:05, 10:05, 11:05), using your Homebridge server's timezone.

## What a check does

- The plugin asks the Homebridge UI for the list of installed plugins and compares installed versions against the latest available versions.
- Depending on your settings it can also check for Homebridge itself, Homebridge UI, Node.js and Docker image updates.
- If any enabled source has an update available, the main sensor trips (motion / contact / occupancy / leak — whichever type you chose).
- If automatic updates are enabled and an update or restart fails, the separate failure sensor trips.

## Logging

- The **first check of each day** logs its findings at the normal (info) level, so you get one daily summary in your log.
- Later checks the same day log at debug level, unless something *new* is found — a newly available update is always logged at info level.
- The "first check of the day" marker resets at midnight.

## Credits

- Thanks to @JurgenLB for first documenting the check schedule ([#266](https://github.com/homebridge-plugins/homebridge-updater/pull/266)).
