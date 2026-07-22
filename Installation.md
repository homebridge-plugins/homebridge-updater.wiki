## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Updater` and install the `@homebridge-plugins/homebridge-updater` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-updater
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can choose which HomeKit sensor type represents an available update and which kinds of update to check for.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, an update sensor *should* be added to your Homebridge instance.
