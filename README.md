# Quick Settings for Linux Mint

A Cinnamon panel applet that puts everyday system controls in one popup.

## Features

**Pills**
- Wired, Wi-Fi, Bluetooth and VPN: switch on or off, or open the arrow to pick a connection
- Power Mode
- Fan Curve (Framework laptops)
- Night Light, Keep Awake and Airplane Mode

**Sliders**
- Volume, with output and input selection
- Laptop screen brightness
- Brightness and contrast for each external monitor

**Also**
- Battery status, screenshot, settings, lock and power off
- Scroll on the panel icon to dim or brighten external monitors

Right-click the applet and choose **Configure** to hide what you don't use and change the colours, sizes and animation.

## Install

```bash
git clone https://github.com/luciotorelli/quicksettings-mint.git
mkdir -p ~/.local/share/cinnamon/applets
cp -r quicksettings-mint/quicksettings@luciotorelli ~/.local/share/cinnamon/applets/
```

Then right-click the panel, open **Applets** and add **Quick Settings**.

## Optional tools

| Tool | Needed for |
|---|---|
| `ddcutil` | External monitor sliders |
| `power-profiles-daemon` | Power Mode |
| `fw-fanctrl` | Fan Curve |

Without a tool, hide its control in **Configure**. If monitors aren't detected, check that `ddcutil detect` works without `sudo`.

## Scope

This project targets Linux Mint only. Other distributions aren't tested or supported here, but forks for them are welcome.

## License

Copyright (C) Lucio Torelli

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 2 of the License, or (at your option) any later version. See [LICENSE](LICENSE).
# Quick Settings Panel for Linux Mint

## Project Overview
Quick Settings Panel for Linux Mint that provides users with quick access to essential system settings. While Linux Mint is my favourite Linux flavor, I have been missing a quick settings panel.

## User Stories
The following user stories describe what users should be able to do with the Quick Settings Panel:

- **Wi-Fi Management**: Users should be able to turn Wi-Fi on and off with a single click and access Wi-Fi settings for more advanced options.

- **Bluetooth Management**: Users should be able to turn Bluetooth on and off easily and access Bluetooth settings to manage connected devices.

- **Wi-Fi Settings**: Users should be able to access the Wi-Fi settings for more advanced management of Wi-Fi networks.

- **Bluetooth Settings**: Users should be able to access Bluetooth settings to manage paired devices and other Bluetooth options.

- **Laptop Screen Brightness**: Users should be able to adjust the brightness of their laptop monitor directly from the panel.

- **Battery Status and Power**: Users should be able to check the current battery level of their laptop and manage power settings.

- **Volume Control**: Users should be able to change the system volume using a simple slider.

- **Monitor Controls**: Users should be able to change the contrast and brightness of connected monitors using `ddcutil`.

- **Night Light Control**: Users should be able to turn the night light on or off, reducing blue light and making the screen easier on the eyes during nighttime use.

- **Shutdown Button**: Users should have a button that allows them to shut down the system directly from the Quick Settings Panel, providing a quick and easy way to power off their computer.

## Agile Sprints Table
| Implemented | Sprint | Note |
|-------------|--------|------|
| [ ] | **Sprint 1: Wi-Fi Toggle & Settings** |  |
| [ ] | **Sprint 2: Bluetooth Toggle & Settings** |  |
| [ ] | **Sprint 3: Laptop Screen Brightness & Battery** |  |
| [ ] | **Sprint 4: Volume & Monitor Controls** | Note: `ddcutil` needs to be installed. |
| [ ] | **Sprint 5: Night Light & Shutdown Button** |  |
