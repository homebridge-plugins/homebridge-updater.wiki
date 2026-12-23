⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Plugin Update",
   "sensorType": "motion",
   "failureSensorType": "motion",
   "platform": "HomebridgeUpdater"
}
```

- ⚠️ The `"platform": "HomebridgeUpdater"` line **must not** be changed
- No account is needed. `sensorType` chooses which HomeKit sensor represents "an update is available" and `failureSensorType` which sensor represents "a check failed" - for example `motion`, `contact` or `occupancy`.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `enableMatter` | `boolean` | `true` | Enable Homebridge Matter support when running on Homebridge v2.0 or later with Matter enabled. |
| `initialCheckDelay` | `number` | `10` | Delay in seconds before performing the initial update check after startup |
| `checkNodeUpdates` | `boolean` | `false` | Check if a newer LTS version of Node.js is available. |
| `checkNpmUpdates` | `boolean` | `false` | Check if a newer npm version is available. Ignored when npm is not installed. |
| `checkHomebridgeUpdates` | `boolean` | `true` | Check if an update is available for the Homebridge server |
| `checkHomebridgeUIUpdates` | `boolean` | `true` | Check if an update is available for the Homebridge UI |
| `checkPluginUpdates` | `boolean` | `true` | Check if updates are available for any installed plugins |
| `checkDockerUpdates` | `boolean` | - | Check if Docker image updates are available (ignored if not running in Docker container) |
| `respectDisabledPlugins` | `boolean` | `true` | When enabled, respects the 'Hide update notifications for this plugin' setting from homebridge-config-ui-x. Plugins marked to hide updates will not trigger notifications. |
| `autoUpdateNode` | `boolean` | `false` | Automatically update Node.js using hb-service update-node when a new LTS version is available and supported. |
| `autoUpdateNpm` | `boolean` | `false` | Automatically update npm when a newer version is available. Ignored when npm is not installed. |
| `autoUpdateHomebridge` | `boolean` | `false` | Automatically install Homebridge updates when available (requires homebridge-config-ui-x and sufficient npm privileges) |
| `autoUpdateHomebridgeUI` | `boolean` | `false` | Automatically install Homebridge Config UI updates when available (requires homebridge-config-ui-x and sufficient npm privileges) |
| `autoUpdatePlugins` | `boolean` | `false` | Automatically install plugin updates when available (requires homebridge-config-ui-x and sufficient npm privileges) |
| `allowDirectNpmUpdates` | `boolean` | `false` | Allow automatic updates using direct npm commands even when homebridge-config-ui-x is not available (requires sufficient npm privileges) |
| `autoRestartAfterUpdates` | `boolean` | `false` | Automatically restart Homebridge after successful automatic updates to apply changes |
| `autoUpdateSkipMajorVersions` | `boolean` | `false` | Only auto-update minor and patch versions. New major versions are still shown as available but are left for you to install manually, to avoid unexpected breaking changes. |
| `autoUpdateWindowsEnabled` | `boolean` | `false` | Checks keep their existing startup and hourly schedule. Installations can start only during an allowed window in the Homebridge server/container timezone. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### Allowed update windows (`autoUpdateWindows`)

Windows are combined. Overnight windows belong to the starting day. Start is inclusive, end is exclusive. An active installation and required service restarts can finish after closing. A window must include a scheduled check to run updates.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `days` | `array` | - | Starting weekdays |
| `start` | `string` | - | Start time (HH:MM) |
| `end` | `string` | - | End time (HH:MM, different from start) |
