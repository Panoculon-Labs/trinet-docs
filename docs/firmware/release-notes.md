---
title: Firmware release notes
description: What's new in every Trinet camera firmware release, from 0.2.0 to the latest.
---

# Firmware release notes

Newest first. Products: **Mono** = Trinet Mono, **Stereo** = Trinet Stereo, **Stereo GS** = Trinet
Stereo GS. To update, see [Update the firmware](index.md).

## 0.5.18 (Stereo, Stereo GS) and 0.5.17 (Mono) — 12 December 2026 { #0518 }
<span class="trinet-badge">Mono</span> <span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span>

A recording-safety release: the status light now tells you the truth about every take. Trinet Mono
gets it as **0.5.17**, Trinet Stereo and Stereo GS as **0.5.18**.

- **Green means the take is completely saved.** After you stop, the light turns green only once
  the take is fully saved. If the camera could not finish saving it, the light turns
  <span class="led led-yellow"></span> **solid yellow** instead: the recording is on the card and
  it is safe to unplug, and the camera tries again the next time it starts. After three failed
  tries the take is marked with a `.unfinalizable` file, for repair on a computer — see
  [Files on the card](../get-started/files-on-the-card.md#a-take-that-was-not-completely-saved).
  Before, the light could turn green over a take that was not completely saved.
  [Wireless status](../app/wireless-status.md) shows such a take as *Stopped unexpectedly*.
- **If the camera stops saving video, you see it.** When no video reaches the card for 20 seconds,
  the camera ends the take, blinks red, saves what it has and returns to green (or yellow). In a
  kit, the whole kit stops. Before, the light could stay blue with nothing being saved — on Stereo,
  a split recording could even run to its full length with empty video files.
- **FAT32 cards are refused.** FAT32 cuts every file at 4 GB — about 55 minutes of one Stereo eye,
  about 70 minutes on Mono — while the light stayed blue. The camera now won't record on a FAT32
  card: the light blinks red and Wireless status shows the card as not OK. Format the card
  **exFAT** — see [Memory cards](../power-and-care/memory-cards.md#formatting).
- **Long recordings finish reliably**, however long they are. Very long takes (many hours) could
  run out of memory while being saved and were left unfinished.
- In a split recording, a part that could not be finished no longer ends the recording.
- <span class="trinet-badge">Mono</span> **No 8-hour limit.** A take records until you stop it or
  the card is full. Before, takes were saved and stopped at 8 hours.
- <span class="trinet-badge">Mono</span> **Saving is much faster** — the white light after a stop
  no longer grows by about two minutes per hour of recordings on the card.
- <span class="trinet-badge">Mono</span> **Room to finish.** Recording stops while there is still
  enough space on the card to save the take properly. After a card-full or FAT32 stop, insert a
  card with space (or reformat it as exFAT) and the camera turns green within a few seconds — no
  need to disconnect power.
- <span class="trinet-badge">Mono</span> **Motion-data timing survives a stall**, as on Stereo from
  [0.5.17](#0517).

## 0.5.17 (Stereo, Stereo GS) — 25 November 2026 { #0517 }
<span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span>

Trinet Mono 0.5.17 is the recording-safety release [above](#0518).

- **No more freezes after connecting to the app.** On some cameras, setting the camera's time —
  which the app does every time it connects — froze the camera for a few seconds: video frames were
  dropped and the motion-data timestamps jumped by about 2.5 seconds, then crept back over about a
  minute and a half. A take started within about three minutes of connecting could be affected,
  for example as a poor camera–motion calibration. Fixed.
- **Date and time:** the app still sets the camera's clock on every connection. Without the clock
  accessory, a Stereo camera now forgets the date when it restarts, as Trinet Mono always has —
  connect it to the app before recording, or fit the clock accessory. See
  [Camera clock](../app/camera-settings.md#camera-clock).
- **Motion-data timing survives a stall.** If the camera is held up for more than a second, the
  motion data now shows an honest gap with correct timestamps on both sides, instead of samples
  stamped late. The `.imu` header counts these gaps.
- If power is lost while a take is stopping, at most about one second of motion data is lost
  (was about two).
- <span class="trinet-badge">Stereo</span> **50 Hz mains by default** (was 60 Hz), like Stereo GS.
  An update no longer switches a 50 Hz camera to 60 Hz. A value you saved in the app still applies;
  in 60 Hz countries, check [Location](../app/camera-settings.md#video) after updating.
- <span class="trinet-badge">Stereo GS</span> **New colour tuning.** Truer colour under every kind
  of light — average colour error in daylight is about a third of what it was, skin tones included —
  and about half the grain indoors, with noise reduction on card recordings. Cameras with
  settings saved from the app get the new noise reduction too.

## 0.5.16 — 18 November 2026 { #0516 }
<span class="trinet-badge">Mono</span> <span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span>

- **The exposure range you set is always respected**, on card recordings as well as over USB.
  The maximum is a hard limit. Under mains lighting the camera still picks a flicker-free exposure
  when one fits under your maximum (10 ms at 50 Hz, 8.33 ms at 60 Hz); if your maximum is shorter,
  the maximum wins and you may see some flicker. Before, Stereo card recordings used 0.1–25 ms
  whatever you set. **0.05 ms** is now accepted as the minimum. See
  [Camera settings](../app/camera-settings.md#video).
- **Settings apply without a restart.** Exposure range and mains frequency apply at once;
  bitrate, rate control and keyframe interval the next time the stream starts; the card audio
  format from the next recording. The app tells you which. (Rotating the picture, the audio sample
  rate, the boot mode and *Restore defaults* still restart the camera.)
- **Motion data starts with the first saved frame**, a few milliseconds before it, instead of about
  half a second early. Each part of a split recording covers its own first frame too.
- **Audio follows the 180° rotation:** with the picture rotated, the left and right sound channels
  are swapped as well, so what is on the left of the picture is heard on the left.
- **Encrypted recordings.** The camera can encrypt everything it writes to its card, with the key
  managed from the app. See [Encrypted recordings](../data/encryption.md).
- **If power is lost while a take is finishing, no video is lost.** The automatic repair used to
  drop the last second of a take cut off while the light was white; it now keeps every frame.
- <span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span>
  **Left and right start and end on the same frame**, so both videos of a take have the same
  number of frames, and the frame number in the `.vts` names the same moment in both eyes. In
  earlier firmware one eye could start or end one frame before the other — pair those recordings
  by the `.vts`, as described in
  [Left and right on Trinet Stereo](../data/sync.md#left-and-right-on-trinet-stereo).
- <span class="trinet-badge">Stereo</span> **Clock accessory and button:** with the clock accessory
  fitted, recordings keep the correct date and time; the record button responds to every press.
- <span class="trinet-badge">Mono</span> **Split recordings work.** With a split length set, the
  camera used to stop after the first part and ignore the button until it was unplugged. Each part
  is now saved as `recording<session>_1`, `_2`, … and the button stops the recording as usual.

## 0.5.15 — 3 November 2026 { #0515 }
<span class="trinet-badge">Mono</span> <span class="trinet-badge">Stereo GS</span>

- **Clock accessory:** with the clock accessory fitted, recordings keep the correct date and time.
- The record button responds to every press, including quick taps while recording.
- Mono: available on cameras ordered with card encryption.

## 0.5.14 — 26 October 2026 { #0514 }
<span class="trinet-badge">Mono</span> <span class="trinet-badge">Stereo</span>

- Rotating the picture 180° no longer stops the camera working as a USB webcam.

## 0.5.13 — 21 October 2026 { #0513 }
<span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span>

- **Split recordings are clean.** A long recording can be split — chunked — into takes of a set
  length. Each
  take now starts and ends cleanly, with none of the frozen video that could appear a few seconds
  into a take in earlier firmware. There is a **pause of 10–20 seconds between takes** while the
  camera finishes writing the one before: the light stays on, and the camera starts the next take by
  itself.
- **The app shows the split length the camera is actually using.** A camera set up at the factory to
  split its recordings used to report "off" until you chose a length yourself. It now reports the
  length it will use.
- Audio and video stay in step across a split, and each take plays on its own.
- **Stream to an iPhone.** Stereo and Stereo GS now work in iPhone mode, streaming both eyes side by
  side to an app built with the [iOS SDK](../sdk/ios.md), in H.264 or H.265.
- **New settings for apps:** split recordings, rotating the picture 180° for an upside-down mount, and
  an uncompressed `.wav` copy of the audio beside each card recording.

## 0.5.10 – 0.5.12 — 3–12 October 2026 { #0510 }
<span class="trinet-badge">Mono</span> <span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span>

- <span class="trinet-badge">Stereo</span> **Exactly 30 fps.** Stereo card recordings now run at
  30.000 fps; they ran at 29.94 fps before. (Kits still record at about 29.7 fps
  [on purpose](../products/wrist-kit.md).)
- <span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span> **Card
  recordings hold their 10 Mbps per eye.** In calm scenes they used to come out well below it.
- <span class="trinet-badge">Stereo GS</span> **No motion trails.** Temporal noise reduction, which
  could leave faint trails behind fast motion, is off by default. Turn it on in
  [Camera settings](../app/camera-settings.md#picture) (app 0.5.4) if you prefer less grain in
  still, dim scenes.
- <span class="trinet-badge">Stereo GS</span> Fixed cameras that restarted in the middle of a take
  or stalled briefly; card recordings default to H.264.
- **iPhone mode matches USB webcam mode** — the same picture and the same frame and motion timing.

## 0.5.9 — 28 September 2026 { #059 }
<span class="trinet-badge">Mono</span> <span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span>

- **Wireless status.** Cameras recording to their card now broadcast their status — recording or
  idle, card, take, kit — over Bluetooth to the [Trinet app](../app/wireless-status.md). No
  connection needed.
- Each camera announces its **model and firmware version**, so you can see at a glance which cameras
  need an update.
- Card recordings can be placed on **UTC time** with the Trinet-tools
  [wireless UTC tool](../toolkit/wireless-utc.md).
- **Trinet Mono** receives all the recording-reliability improvements from 0.5.5–0.5.8, and the
  choice of H.264 or H.265 for card recordings.
- **Stereo GS:** the first frames of each take are now timestamped correctly.

## 0.5.8 (Stereo GS) — 21 September 2026 { #058-gs }
<span class="trinet-badge">Stereo GS</span>

- Every take after power-on now records, not only the first.
- Fixed occasional black or white blocks in recordings from a warm camera.
- Better image quality: much less grain, crisper edges without halos, no colour tint at the frame
  edges, and no softening after motion.
- A Stereo GS camera in a kit no longer freezes mid-take, and a camera recording on its own no
  longer uses the kit's timing.

## 0.5.8 — 18 September 2026 { #058 }
<span class="trinet-badge">Stereo</span> <span class="trinet-badge">Stereo GS</span>

- **Interrupted recordings are repaired automatically** after a power loss, losing at most the last
  second.
- A slow memory card can no longer corrupt video frames or the card's file system.
- Starts up in seconds even with a full card.
- Audio no longer skips or repeats in some players.
- A kit that briefly lost sync now re-syncs for later takes.

## 0.5.7 — 14 September 2026 { #057 }
<span class="trinet-badge">Stereo</span>

- Stereo card recordings are **H.264** again by default — widely compatible, fast to decode, one
  keyframe per second.
- New: choose **H.264 or H.265** for card recordings from the app; the choice applies to the next
  take, no restart. (Mono gains this in 0.5.9.)

## 0.5.6 — 11 September 2026 { #056 }
<span class="trinet-badge">Stereo</span>

- Long stereo takes (25 minutes and more) now finish saving on the camera.
- Recovery after a power loss can no longer make a take look longer than it was, and recovered takes
  keep the camera's identity.
- Runs slightly cooler, with less motion smear.
- The light stays white — *don't power off* — while recovery runs.

## 0.5.5 — 8 September 2026 { #055 }
<span class="trinet-badge">Stereo</span>

- Stereo recordings no longer stop after about ten minutes as the camera warms up.
- The overheating limit can be tuned per camera for different mounts.
- **Stereo cameras can now be updated from the app.** (Earlier stereo firmware needs a one-time
  update from us — [contact us](../support/index.md).)
- The light shows the correct colour in update mode.

## 0.5.4 — 29 August 2026 { #054 }
<span class="trinet-badge">Mono</span> <span class="trinet-badge">Stereo</span>

- A long button press no longer switches the camera's mode by accident; modes are set by the memory
  card and the app.
- On Trinet Stereo, an inserted memory card now decides the mode, as on Mono.
- Trinet Stereo gets the improved image look from 0.5.3.

## 0.5.3 — 23 August 2026 { #053 }
<span class="trinet-badge">Mono</span>

- Natural colours in daylight and correct exposure in direct sun.
- Faster white-balance and exposure settling.
- Saved camera settings no longer override image-tuning improvements in updates.
- Default mains frequency is 60 Hz, changeable in the app.

## 0.5.2 — 21 August 2026 { #052 }
<span class="trinet-badge">Mono</span>

- Recordings carry the camera's identity and calibration inside the video file.
- One set of bitrate and image settings now applies to streaming and card recording alike.
- Better accuracy for long multi-camera sync takes.
- Card recordings expose correctly in sunlight and use your saved microphone settings.
- New *Restore defaults* setting.

## 0.5.1 — 21 August 2026 { #051 }
<span class="trinet-badge">Mono</span>

- Audio stays in sync with video over long recordings.

## 0.5.0 — 6 August 2026 { #050 }
<span class="trinet-badge">Mono</span>

- Detects flickering mains lighting and adjusts exposure to avoid banding.

## 0.4.0 – 0.4.2 — 6 August 2026 { #040 }
<span class="trinet-badge">Mono</span>

- Exposure recovers from indoor to outdoor within about a fifth of a second, including sunlit scenes.

## 0.3.2 – 0.3.8 — 5–6 August 2026 { #032 }
<span class="trinet-badge">Mono</span>

- Automatic anti-flicker exposure: flicker-free indoors without overexposing outdoors.
- Smooth transitions between indoor and outdoor exposure.

## 0.3.1 — 3 August 2026 { #031 }
<span class="trinet-badge">Mono</span>

- Fixes corrupted or very slow live video on some Android phones with a more robust USB transfer
  mode.

## 0.3.0 — 2 August 2026 { #030 }
<span class="trinet-badge">Mono</span>

- Ships the tuned image profile in the firmware.

## 0.2.2 — 14 July 2026 { #022 }
<span class="trinet-badge">Mono</span>

- No more microphone crackle on card recordings.
- Louder card recordings with automatic gain (can be turned off).
- Motion data stays aligned with video to under 1 ms across a whole recording.

## 0.2.1 — 23 June 2026 { #021 }
<span class="trinet-badge">Mono</span>

- An inserted memory card now always decides the mode: a card without a mode file records.
- The app can switch the camera into card-recording mode.

## 0.2.0 — 20 June 2026 { #020 }
<span class="trinet-badge">Mono</span>

- Overheating protection while streaming: the app pauses recording until the camera cools, then
  resumes.
- Camera image tuning and calibration can be updated from the app.
