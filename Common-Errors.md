Here are some of the common problems you may experience with the plugin and how to resolve them.

## No Update Sensor Appears

- Check the `sensorType` you chose - it decides which kind of HomeKit sensor represents "an update is available".
- Restart Homebridge after any configuration change.
- Give the plugin a moment after startup - the first check runs after `initialCheckDelay` seconds.

## Updates Not Being Detected

- Make sure the relevant check is enabled (for example `checkHomebridgeUpdates`, `checkPluginUpdates`).
- Only stable releases are counted as available updates. The exceptions are a plugin you chose beta updates for in the Homebridge UI, and the Homebridge UI itself when its update policy is set to beta.
- Docker image updates are only checked when the plugin is running inside the official Homebridge Docker image.

## Automatic Updates Not Working

- Automatic installs need homebridge-config-ui-x and sufficient npm privileges. Without the UI, only direct npm updates work, and only when `allowDirectNpmUpdates` is on. Otherwise the log shows `Auto-update is enabled, but homebridge-config-ui-x is not configured and allowDirectNpmUpdates is disabled.`
- If an update installs but the same update keeps being offered, the plugin stops retrying it so that Homebridge does not restart in a loop. The log shows `Skipping auto-update of ... it was already updated but is still reported as out of date`, and automatic updates of that version are paused for 24 hours. Install the update from the Homebridge UI instead.
- Updates installed through the Homebridge UI restart Homebridge on their own. `autoRestartAfterUpdates` only matters for updates installed directly with npm: npm itself, or updates made with `allowDirectNpmUpdates` when the Homebridge UI is not available.

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-updater/issues?q=is%3Aissue) - someone may have had the same problem.
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-updater/issues/new/choose) and include your Homebridge log. For more detail in the log, turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart.
