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
