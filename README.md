# Twitchify Watch Sync Helper

The small Windows helper for **Watch Sync** in the **Twitchify** widget for iCUE (CORSAIR XENEON EDGE). It passes the Twitch tabs open in your browser (from the Twitchify Watch Sync extension) to the widget. It sleeps until iCUE runs.

It replaces the Twitchify Watch Sync Helper module of **Qaem Hub**, which is discontinued. It uses the same port and protocol, so the widget you already have keeps working: there's nothing to update in iCUE.

**[Setup guide](SETUP.md)**: step-by-step setup and troubleshooting. Also on the QaemDev website: https://qaemdev.com/guides/twitchify-setup

## Install

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The installer refuses to run while Qaem Hub is installed.
2. Download **[the latest Twitchify Watch Sync Helper installer (.msi)](https://github.com/QaemAlManasif/twitchify-watch-sync-helper/releases/latest)** from Releases.
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

Windows may say "Windows protected your PC", because the installer isn't code-signed yet. Choose **More info > Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published here.

## What it does on your PC

- Installs into `%LOCALAPPDATA%\TwitchModeration` (the same folder earlier versions used, so your settings are kept).
- Starts with Windows (asleep until iCUE runs), and when the widget opens `twitchify-helper://`.
- Listens only on this PC: `127.0.0.1:57123` (widget and browser extension). Nothing is reachable from the network.
- Downloads nothing and updates nothing by itself. New versions are published here as releases.

## Uninstall

Settings > Apps > Installed apps > **Twitchify Watch Sync Helper** > Uninstall. Your settings and log stay in `%LOCALAPPDATA%\TwitchModeration`; delete that folder to remove them as well.

## Support

- [Setup guide](SETUP.md)
- QaemDev website: https://qaemdev.com/guides/twitchify-setup
- https://qaemdev.com/products/twitchify

