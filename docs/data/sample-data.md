---
title: Sample data
description: Download real Trinet recordings — Stereo, Stereo GS and Wrist Kit — with video, motion data, per-frame timestamps and calibration, straight from the camera, plus annotated LeRobot datasets.
---

# Sample data

Real recordings from Trinet cameras, exactly as the camera wrote them to its memory card — so you
can try your pipeline before you have a camera. Every sample includes the video for each eye, the
motion data (`.imu`), the per-frame timestamps (`.vts`) and the camera's calibration.

<figure>
  <video class="sample-clip" autoplay muted loop playsinline preload="metadata" poster="../../assets/video/wristkit-sample-poster.jpg">
    <source src="../../assets/video/wristkit-sample.mp4" type="video/mp4">
  </video>
  <figcaption>Wrist Kit sample: a Trinet Stereo GS head camera (top: rectified left and right eyes) and
  two Trinet Mono wrist cameras (bottom left and centre), all on one timeline. Depth and the point
  cloud were computed afterwards on a computer — the camera itself does not output depth.</figcaption>
</figure>

## Download

All samples are in one public Google Drive folder:
**[Trinet sample data ↗](https://drive.google.com/drive/folders/1ov4ORRtFXlk5liHmQoorvy957q_AnexZ)**.
Most sample folders have a README with a quick start.

!!! tip "New samples"
    We add new recordings from time to time, most often Stereo GS and Wrist Kit takes. To see the
    latest — including any not yet listed on this page — open the
    **[Stereo GS + Wrist samples folder ↗](https://drive.google.com/drive/folders/1sKIMSfn9KghECe9vZZAgXywVFIdXB2Rb)**.

### Trinet Stereo GS (global shutter)

| Sample | What's in it | Length (min:s) |
|---|---|---|
| [Sample 1 — with wrists ↗](https://drive.google.com/drive/folders/1OYBGV_ZUmXnRciRyUehjHx_uJLSfc32O) | Wrist Kit: Stereo GS head camera plus left and right Mono wrist cameras, one folder each | 2:23 |
| [Sample 2 — with wrists ↗](https://drive.google.com/drive/folders/1_-ICq36UDDlZElKlGw96gzk1RKtC1lZQ) | Wrist Kit: Stereo GS head camera plus left and right Mono wrist cameras | 1:57 |
| [Sample 3 — stereo only ↗](https://drive.google.com/drive/folders/10vYXm1nYR6xmvYiieAnkrRKDiQ3EKkw7) | Stereo GS head camera, H.264, with extracted `calibration.json` | 1:54 |
| [Sample 4 — stereo only, H.265 ↗](https://drive.google.com/drive/folders/13b5Yx6_JwX1jj0QfJEnlpXrqwS6NPnSV) | Stereo GS head camera, H.265, plus an **MCAP** file for Foxglove / ROS 2 | 0:47 |
| [Sample 5 — with wrists, annotated ↗](https://drive.google.com/drive/folders/1tbNvJ9eyYS7A9HBcYgltspmtDMldwdt3) | Wrist Kit: packing — wrapping and taping parts. Plus an [annotated dataset](#annotated-samples) (6 episodes) | 2:56 |
| [Sample 6 — with wrists, annotated ↗](https://drive.google.com/drive/folders/1goYsuvssmSLFMggPsKUiH2bOI06y9pHT) | Wrist Kit: assembly — fitting electronics into casings. Plus an [annotated dataset](#annotated-samples) (15 episodes) | 6:51 |
| [Sample 7 — with wrists, annotated ↗](https://drive.google.com/drive/folders/1VveAEz_wO-dhTCoMy1yiyONkLYfCMsho) | Wrist Kit: taking apart and refitting a robot-arm gripper with hand tools. Plus an [annotated dataset](#annotated-samples) (8 episodes) | 3:38 |

Samples 5–7 are Wrist Kit takes in folders `StereoGS`, `LeftMono` and `RightMono`, all H.264 at
1920 × 1080 and about 30 fps.

### Trinet Stereo (rolling shutter)

| Sample | What's in it | Length (min:s) |
|---|---|---|
| [Sample 1 ↗](https://drive.google.com/drive/folders/1SxEgG_ZWfVt9zQsPwvQ6se9q9DwOaacg) | Stereo head camera, H.265 | 1:45 |
| [Sample 2 ↗](https://drive.google.com/drive/folders/1V1xRaBkef56A07VI2NTGJ1utRnpeJOFV) | Stereo head camera | 3:27 |
| [Sample 3 ↗](https://drive.google.com/drive/folders/195yswJrobe-gebEnyIXMjyD1iuwH5bSf) | Stereo head camera | 1:32 |
| [Sample 4 ↗](https://drive.google.com/drive/folders/1P1MJKwRJJXepkitoCYJiyZ6fvdobCGdY) | Stereo head camera, plus a rendered stereo-depth and motion video | 2:01 |

Most samples also include a rendered `visualization` video — the same kind of overview as above —
so you can see what was recorded before you download the raw files.

## Annotated samples

Stereo GS samples 5–7 each come with a `.zip` holding an annotated version of the take as a
**[LeRobot](https://github.com/huggingface/lerobot) v3.0 dataset**. Use it to see what training data
from a Wrist Kit looks like, or to try a policy-learning pipeline before you record your own.

| Sample | Task | Episodes | Frames |
|---|---|---|---|
| 5 | Packing: wrap and tape parts | 6 | 5,179 |
| 6 | Assembly: fit electronics into casings | 15 | 10,918 |
| 7 | Robot-arm gripper: loosen, refit and tighten with hand tools | 8 | 6,393 |

Each dataset contains:

- **Three videos**: the head camera and the left and right wrist cameras, at 960 × 540 and about
  30 fps.
- **Per frame, for each hand**: the wrist's position (metres) and orientation (6D rotation), and a
  grip value from 0 (open) to 1 (closed). These 20 values are the `observation.state`; the `action`
  is the next frame's state.
- **Head-camera pose**, hand keypoints and per-frame validity masks.
- **Language labels**: a task for each episode (for example "wrap and tape the first component")
  and finer sub-task labels.

Faces are blurred in all three dataset videos. The raw camera files in the same folder are not
blurred. `meta/info.json` in each dataset describes every field, its units and its coordinate frame.

## What's raw and what isn't

The camera writes only the per-eye `.mp4` files, the `.vts` timestamps, the `.imu` motion data and a
small `.tel` telemetry file. Everything else in a sample folder — visualization videos, depth,
`calibration.json` (the calibration is also embedded in each `.mp4`) and MCAP files — was produced
afterwards on a computer with the [Python toolkit](../toolkit/index.md). The annotated datasets
were also produced afterwards on a computer, not by the camera.

## Open a sample

1. Install the [Python toolkit](../toolkit/index.md).
2. [Inspect a recording](../toolkit/inspect-and-repair.md) to see its camera, timing and calibration.
3. [Visualize it and check sync](../toolkit/visualize.md), or
   [export it to MCAP / ROS 2](../toolkit/mcap.md).

For the file layouts, see [File formats](file-formats.md); for how the clocks line up, see
[Timing and sync](sync.md).

!!! note "Sample names"
    Folder READMEs may call the Stereo GS camera "Trinet Pro Stereo GS" — that's the same camera.
    Samples were recorded on firmware from July to December 2026 and read with current tools.
