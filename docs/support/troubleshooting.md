---
title: Troubleshooting
description: Fixes for common Trinet problems — the camera won't record, card errors, power cutting out, the app can't see the camera, kits not starting together, and recordings that won't play.
---

# Troubleshooting

Start with the [status light](../get-started/led-indications.md) — it usually says what's wrong.

## Recording to a card

??? question "The light blinks red slowly"
    The memory card is missing, not detected or was removed. Insert the card (or reseat it) and
    power-cycle the camera. If it continues, try another card and make sure it is formatted
    **exFAT** — see [Memory cards](../power-and-care/memory-cards.md).

??? question "The light is yellow after I stop recording"
    Solid yellow (firmware 0.5.17 on Mono, 0.5.18 on Stereo and Stereo GS) means a take is on the card
    but could not be completely saved. It is safe to unplug, and you can keep recording. The camera
    tries again the next time it starts; if it still can't, it marks the take `.unfinalizable` and you
    can finish it on a computer — see
    [A take that was not completely saved](../get-started/files-on-the-card.md#a-take-that-was-not-completely-saved).
    If it happens often, try another [card](../power-and-care/memory-cards.md).

??? question "The light stays white for a long time after power-on"
    White at start-up is normal: the camera is processing recordings from earlier sessions — for
    example repairing a take after power was pulled mid-recording. This can take a while on a large
    card. **Don't power off**; it turns green when done.

??? question "I pressed the button but it didn't start recording"
    - Wait for **green** — the button is ignored while the light is white.
    - A short **red** light means recording couldn't start: check the card has free space, then try
      again.
    - A **fast red blink** when you press the button can mean the card is formatted **FAT32**, which
      firmware 0.5.17 (Mono) and 0.5.18 (Stereo) refuse. Copy your recordings off and format the card
      exFAT — see [Formatting](../power-and-care/memory-cards.md#formatting).
    - After a card-full stop on Mono, insert a card with space. With firmware 0.5.17 or newer the light
      turns green within a few seconds; on earlier firmware reconnect power before recording again.

??? question "The recording stopped by itself"
    - **Fast red blink:** the card is full — see [Memory cards](../power-and-care/memory-cards.md).
    - **Red blinks after recording for a while** (three blinks on Mono; a fast blink for about 3 s on
      Stereo): no video reached the card for 20 seconds, so the camera ended the take and saved what it
      had. The card is usually too slow or worn out — see
      [If a recording has gaps](../power-and-care/memory-cards.md#if-a-recording-has-gaps).
    - **Mono, after 8 hours, with firmware before 0.5.17:** takes were saved automatically at 8 hours;
      tap to record again. From 0.5.17 there is no limit.
    - **After about 55 minutes (Stereo) or 70 minutes (Mono) on firmware before 0.5.17 / 0.5.18:** the
      card is formatted FAT32, which cuts files at 4 GB. Format it exFAT.
    - **Mono, light stayed blue with no new file for a few minutes:** a cooling pause; recording
      resumes by itself as the next part.
    - **Stereo, solid red then off:** the camera overheated and switched off — see
      [Heat](../power-and-care/thermal.md).
    - **Power cut out:** see *power* below.

??? question "The camera switches off or restarts during recording"
    Most often the **power bank** switches off at the camera's low power draw, or the **cable** is
    worn. Try a [bank known to work](../power-and-care/power-banks.md) and a good USB-C cable, and
    don't press the power bank's button during a recording. Takes interrupted by power loss are
    repaired automatically the next time the camera starts.

## USB and the Trinet app

??? question "The app doesn't see the camera"
    - Remove the memory card (or use a `mode=uvc` [mode file](../get-started/modes.md)) and reconnect —
      the light should be **white**.
    - Allow access when Android asks; if you declined, unplug and reconnect the camera.
    - Your phone needs USB-C host (OTG) support. Try another cable, and avoid USB hubs.
    - Close other apps that might be using the camera.

??? question "The preview stutters, freezes or disconnects"
    Use a short, good-quality USB-C cable directly into the phone, and keep the app and camera
    firmware up to date. The stream-health readout shows the measured frame rate.

??? question "A setting is greyed out with *Update the camera firmware*"
    That feature needs newer camera firmware — [update the firmware](../firmware/index.md).

??? question "The firmware update doesn't start or fails"
    Remove the memory card, reconnect, wait for the app to show the camera as connected, and try
    again; keep the camera plugged in while the light is pink. Stereo cameras on firmware older than
    0.5.5 need a one-time update from us — [contact us](index.md).

## Wrist Kit

??? question "Only one camera starts recording"
    Check each camera has its radio-beacon adapter attached and is **green**, then
    [pair the kit again](../get-started/wrist-kit-setup.md#pair-cameras-into-a-kit).

??? question "A camera doesn't appear in Wireless status"
    Wireless status needs camera firmware **0.5.9 or newer** and the broadcast switched on (it's on by
    default). Update the camera, and make sure Bluetooth is on for the phone.

??? question "Trinet Mono stays green after I take the card out"
    Trinet Mono checks for the card when it powers on and when you start a recording, but not while
    it is idle: after you remove the card the light stays green. Pressing the button then shows that
    there is no card. Trinet Stereo and Stereo GS notice a removed card straight away (blinking red)
    and go back to green when it is inserted. To be safe, insert the card before powering on Mono.

??? question "Encrypted takes won't play"
    They play only after decryption with your private key. See
    [Encrypted recordings](../data/encryption.md#decrypt-recordings).

## Files and playback

??? question "A recording plays as only one second, or an uploader rejects it"
    Run the toolkit's [repair script](../toolkit/inspect-and-repair.md#recording-shows-only-one-second-repair-it)
    — it fixes the file index without re-encoding.

??? question "My recordings are dated 1980, 1970 or 2021"
    The camera's clock was not set when it recorded. Before a session, connect the camera to the
    Trinet app and check **Camera settings → Camera clock**. To fix takes already recorded, give
    them their real start time with the toolkit's
    [set recording time tool](../toolkit/set-recording-time.md); the video and data are not changed.

??? question "I can't open the .imu or .vts files"
    They are binary data files. Use the [Python toolkit](../toolkit/index.md) or the
    [SDK](../sdk/index.md), or see [File formats](../data/file-formats.md).

??? question "H.265 recordings won't play"
    Some players and tools don't support H.265. Switch card recordings back to H.264 in
    [Camera settings](../app/camera-settings.md#video), or use a player such as VLC.

??? question "Motion data seems to lag the video by tens of milliseconds"
    You are probably aligning with the video's playback timestamps or the computer's clock. Use the
    recorded frame timestamps — see [Timing and sync](../data/sync.md).

## Still stuck?

[Contact us](index.md) with your camera model, firmware version and what the light shows.
