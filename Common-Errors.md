Here are some of the common problems you may experience with the plugin and how to resolve them.

## No Update Sensor Appears

- Check the `sensorType` you chose - it decides which kind of HomeKit sensor represents "an update is available".
- Restart Homebridge after any configuration change.
- Give the plugin a moment after startup - the first check runs after `initialCheckDelay` seconds.

## Updates Not Being Detected

- Make sure the relevant check is on. If you edit the JSON yourself, add the setting and set it to `true` (for example `"checkPluginUpdates": true`). A missing setting counts as off.
- A plugin with update notifications hidden in the Homebridge UI is skipped, unless you turn off **Respect disabled plugin update notifications**.
- Only stable releases are counted as available updates. The exceptions are a plugin you chose beta updates for in the Homebridge UI, and the Homebridge UI itself when its update policy is set to beta.
- Docker image updates are only checked when the plugin is running inside the official Homebridge Docker image.

## Automatic Updates Not Working

- Finding and installing Homebridge, Homebridge UI and plugin updates needs the Homebridge UI. Without it, the plugin cannot see these updates, so `allowDirectNpmUpdates` does not help.
- Turn on the matching check as well. For example, **Auto-update Node.js** also needs **Check for Node.js updates**, which is off by default.
- If an update installs but the same update keeps being offered, the plugin stops retrying it so that Homebridge does not restart in a loop. The log shows `Skipping auto-update of ... it was already updated but is still reported as out of date`, and automatic updates of that version are paused for 24 hours. The same pause applies if the first try failed. Install the update from the Homebridge UI instead.
- Updates installed through the Homebridge UI restart Homebridge on their own. `autoRestartAfterUpdates` only matters for updates to npm itself.

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-updater/issues?q=is%3Aissue) - someone may have had the same problem.
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-updater/issues/new/choose) and include your Homebridge log. For more detail in the log, turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart.
