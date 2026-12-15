---
title: FAQ
description: Frequently asked questions about Trinet cameras — recording length, resolution and frame rate, sync, calibration, power, software and buying.
---

# Frequently asked questions

## Recording

??? question "Can Trinet record a full working shift (4–8 hours) without a phone?"
    Yes. Record to the memory card with the button; takes have no length limit. (Mono firmware before
    0.5.17 saved each take automatically at 8 hours.) Plan the **card** (about 7 GB/h Mono, about 10 GB/h Stereo —
    [Memory cards](../power-and-care/memory-cards.md)) and **power** (a 10 000 mAh bank runs a Stereo
    camera for roughly 15 hours — [Power](../power-and-care/index.md)).

??? question "Do settings changed in the app apply when recording to the card?"
    Yes — settings are stored on the camera. On Trinet Mono, bitrate, image and audio settings apply to
    card recordings too. On Stereo cameras, card recordings always use 10 Mbps per eye; the recording
    codec (H.264 / H.265) setting applies to card recordings on all cameras with current firmware.

??? question "How do I check framing without a phone?"
    Card recording doesn't show a preview. Check framing once over USB with the
    [Trinet app](../app/record-and-review.md) (the preview), then record standalone. Many teams do a
    short test take and review it before a session.

??? question "Is the data the same when recording to the card and through the app?"
    Yes: the same video, motion data at the same rate, the same frame timestamps and the same
    calibration — in the same file formats.

??? question "Does the camera split long recordings into several files?"
    Only if you turn on [split recordings](../app/camera-settings.md#set-split-recordings-chunking) —
    otherwise each take is one file set. On Mono a new part is also started after a cooling pause (and,
    before firmware 0.5.17, at 8 hours). On Mono, splitting needs firmware 0.5.16 or newer.

??? question "Can recordings on the card be encrypted?"
    Yes, with firmware 0.5.16 or newer: the camera encrypts everything it writes to the card with a
    key only you hold. See [Encrypted recordings](../data/encryption.md), including what happens if a
    wrong key file is used or the key is lost.

??? question "What is the `.inprogress` or `.unfinalizable` file next to a take?"
    `.inprogress` marks a take that was not completely saved: power was lost while recording or while
    the light was white, or the camera could not finish saving it. The video plays up to that point,
    and the camera repairs the take automatically the next time it starts with that card. After three
    failed tries it renames the marker `.unfinalizable` and leaves the take for you to finish on a
    computer with the [repair script](../toolkit/inspect-and-repair.md#finish-a-take-the-camera-did-not).
    Stop the recording and wait for green before unplugging. See
    [Files on the card](../get-started/files-on-the-card.md#a-take-that-was-not-completely-saved).

??? question "Can I use a FAT32 memory card?"
    No. From firmware 0.5.17 (Mono) and 0.5.18 (Stereo, Stereo GS) the camera refuses to record on a
    FAT32 card — FAT32 cuts every file at 4 GB, which used to end long takes early. Format the card
    exFAT. See [Memory cards](../power-and-care/memory-cards.md#formatting).

??? question "Why are the left and right files of a Stereo take different sizes?"
    Each eye is encoded separately, so the two videos are never exactly the same size. The `.vts`
    files show how many frames each eye holds.

## Video

??? question "What resolution and frame rate does Trinet record?"
    1920×1080 at 30 fps per camera (per eye on stereo). Other frame rates such as 60 or 120 fps are not
    supported by the product, even where the image sensor itself could run faster.

??? question "Can Trinet Stereo GS record 1920×1200 per eye?"
    No. Stereo GS records 1920×1080 per eye.

??? question "Is a different stereo baseline available?"
    Trinet Stereo and Stereo GS have a fixed 70 mm baseline. For other requirements,
    [contact sales](index.md).

??? question "What is the field of view?"
    All Trinet cameras use ultra-wide fisheye lenses; see each product's specifications for the
    effective field of view: [Mono](../products/mono.md), [Stereo](../products/stereo.md),
    [Stereo GS](../products/stereo-gs.md). Exact values for your unit are in its calibration.

## Timing and sync

??? question "How accurate is the sync?"
    Motion data to video: sub-millisecond, hardware-timestamped. Camera to camera in a Wrist Kit: under
    1 ms. See [Timing and sync](../data/sync.md).

??? question "The left and right videos of a Stereo recording look one frame apart"
    Both eyes are captured together, but with firmware before 0.5.16 one eye's video can begin or end
    one frame after the other. Pair frames by the `.vts` files — by frame number or timestamp — never
    by frame position in the videos. From 0.5.16 both eyes start and end on the same frame.
    See [Left and right on Trinet Stereo](../data/sync.md#left-and-right-on-trinet-stereo).

??? question "Why does the motion data start before the video?"
    It covers the first frame's exposure, so it begins a few milliseconds before it. Firmware before
    0.5.16 started the motion data about half a second before the first frame. Align by timestamp;
    the earlier samples can be ignored. See [Timing and sync](../data/sync.md).

??? question "Can Trinet sync to an external clock, timecode or trigger?"
    Trinet cameras have no external timecode, trigger or network time input. Cameras in a
    [Wrist Kit](../products/wrist-kit.md) sync to each other wirelessly, and card recordings can be
    placed on **UTC** afterwards with the [wireless UTC tool](../toolkit/wireless-utc.md) — the way to
    align Trinet with other cameras and sensors.

??? question "What happens if the wireless sync drops during a kit recording?"
    Every camera keeps recording on its own and re-aligns when the link returns. Nothing is lost.

??? question "Can I see live video wirelessly?"
    No. Wireless status shows each camera's recording state, card and take over Bluetooth, but not
    video. Live preview needs a USB connection.

## Motion data and calibration

??? question "What motion data do I get?"
    3-axis accelerometer (±8 g) and gyroscope (±2000 °/s) at 400 Hz on current cameras, plus a 3-axis
    magnetometer at about 100 Hz — with the sample rate recorded in every file.

??? question "Do you publish IMU noise figures?"
    Each [reference calibration](../calibration/reference-calibrations.md) includes conservative IMU
    noise parameters (noise density and random walk) suitable for VIO. For more detailed
    characterisation, [contact us](index.md).

??? question "Is my camera calibrated?"
    See [Calibration](../calibration/index.md): stereo units carry their own factory calibration; mono
    units use the reference calibration for their version, with per-unit calibration available as a
    service.

## Power

??? question "Can I swap power banks mid-shift?"
    The camera has no internal battery, so disconnecting power ends the current take (it is repaired
    automatically when the camera next starts). Stop recording (wait for green) before swapping, or use
    a bank large enough for the whole session.

??? question "Why does my power bank switch off?"
    The camera draws very little power, and many banks mistake that for a charged phone. See
    [Tested power banks](../power-and-care/power-banks.md).

## Software

??? question "Is there an SDK?"
    Yes — for [Android and iOS](../sdk/index.md), plus the [Python toolkit](../toolkit/index.md). Both
    are open source (MIT).

??? question "Does Trinet work with ROS 2, MCAP, Foxglove or LeRobot?"
    Recordings export to [MCAP](../toolkit/mcap.md) for Foxglove and ROS 2. The open file formats and
    Python reader make conversion to other dataset formats straightforward. For an example of
    Wrist Kit recordings as a LeRobot v3.0 dataset, see the
    [annotated samples](../data/sample-data.md#annotated-samples).

??? question "Is there an iPhone app?"
    iPhones connect to Trinet Mono — and to Trinet Stereo and Stereo GS with camera firmware 0.5.13
    or newer — through apps built with the [iOS SDK](../sdk/ios.md). The SDK includes a demo app
    that you build on a Mac and run on your own iPhone; the
    [step-by-step guide](../sdk/ios.md#get-started) takes you through it. The ready-made Trinet app
    on Google Play is for Android.

## Buying and warranty

??? question "How do I buy Trinet, or get a quote?"
    Email sales@panoculonlabs.com, or see
    [panoculonlabs.com/trinet](https://www.panoculonlabs.com/trinet).

??? question "What does the warranty cover?"
    See [Warranty](warranty.md).
