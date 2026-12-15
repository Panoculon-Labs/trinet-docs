---
title: Update the firmware
description: Update Trinet camera firmware from the Trinet app, and check which version your camera runs.
---

# Update the firmware

Camera firmware updates bring new features and reliability fixes — see the
[release notes](release-notes.md). Updates are installed from the [Trinet app](../app/index.md) on
Android.

## Latest firmware

| Camera | Latest version | Released |
|---|---|---|
| Trinet Mono | [0.5.17](release-notes.md#0518) | 12 December 2026 |
| Trinet Stereo | [0.5.18](release-notes.md#0518) | 12 December 2026 |
| Trinet Stereo GS | [0.5.18](release-notes.md#0518) | 12 December 2026 |

This release makes the status light reliable about every take: green only when the take is
completely saved, <span class="led led-yellow"></span> yellow when it is on the card but not
completely saved, and red when the camera stops saving. It also **refuses FAT32 memory cards** —
format your cards exFAT before you update.

## Update from the app

Connect the camera to your phone without its memory card, open **Update firmware** in the Trinet
app and tap **Download & install**. Keep the camera plugged in until the app says it's done —
usually about 30 seconds.

[:material-update: Step-by-step guide with screenshots](../get-started/update-firmware.md){ .md-button .md-button--primary }

!!! success "Safe by design"
    Each camera model has its own update channel, so a camera is never offered firmware for a
    different model, and the camera accepts only genuine Trinet firmware. If an update fails,
    reconnect the camera and try again; if it still won't update, [contact us](../support/index.md).

## Good to know

- **Very old firmware (0.1.5 or earlier):** the update takes about two minutes and then needs you to
  unplug and reconnect the camera.
- **Trinet Stereo on firmware older than 0.5.5:** these cameras need a one-time update from us
  before they can update from the app. [Contact us](../support/index.md).
- **Offline install:** under *Advanced*, the app can install an update file we send you, for sites
  without internet.
- *No updates are published for this camera model yet* means your camera already runs the latest
  firmware available for its model.

## Check your firmware version

- **Update firmware** screen in the app — shows the installed version.
- **[Wireless status](../app/wireless-status.md)** (firmware 0.5.9+) — shows every nearby camera's
  model and firmware, handy for checking a whole kit.
- Recordings made in the app store the firmware version in `meta.json`.

## Keep your cameras current

New features often need both a recent app and recent camera firmware — for example
[Wireless status](../app/wireless-status.md) needs firmware 0.5.9 and app 0.5.3. Update the app
from Google Play and the cameras from the app.
