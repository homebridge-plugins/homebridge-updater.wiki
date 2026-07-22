Here are some of the common problems you may experience with the plugin and how to resolve them.

## No Update Sensor Appears

- Check the `sensorType` you chose - it decides which kind of HomeKit sensor represents "an update is available".
- Restart Homebridge after any configuration change.
- Give the plugin a moment after startup - the first check runs after `initialCheckDelay` seconds.

## Updates Not Being Detected

- Make sure the relevant check is enabled (for example `checkHomebridgeUpdates`, `checkPluginUpdates`).
- Update detection uses the npm `latest` tag, so beta or `next` releases are not counted as available updates.
- Docker image updates are only checked when the plugin is running inside the official Homebridge Docker image.

## Automatic Updates Not Working

- Automatic installs need homebridge-config-ui-x and sufficient npm privileges. Without the UI, only direct npm updates work, and only when `allowDirectNpmUpdates` is on.
- If an update seems to install but the same update keeps being offered, the install may be going to the wrong path (common on some hb-service or Docker setups). Turn off automatic updates and install the update from the Homebridge UI instead.
- Turn on `autoRestartAfterUpdates` if you want Homebridge to restart automatically once an update has been applied.

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-updater/issues?q=is%3Aissue) - someone may have had the same problem.
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-updater/issues/new/choose) and include your Homebridge log (enable debug mode: Homebridge UI → Settings → Log Settings → debug level, then restart).
