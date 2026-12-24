---
title: Fix recording dates
description: Give card recordings a date and time of your choice, in UTC or local time, when the camera's clock was not set (recordings dated 1980, 1970 or 2021).
---

# Fix recording dates

A Trinet camera dates its card recordings from its own clock. If that clock was not set when the
camera recorded (it was not synced with the Trinet app first, or it could not keep the time while
switched off), the takes carry a placeholder date: **1 January 1980, 1970 or 2021**.

The **set recording time** tool fixes this after the fact. Tell it when a take really started, in
**UTC** or in local time; it writes that date and time into the take's video files and sets every
file of the take to it. It works on any take, so it can also correct a date that is simply wrong.

- The video, audio and motion data are **not changed**. Only the date fields in the MP4 header
  are edited in place, so nothing is re-encoded or re-muxed.
- **Encrypted** recordings work too, and still decrypt afterwards.
- Stereo takes (`_L` / `_R`), split recordings (`partNNN`) and every sidecar of a take
  (`.imu`, `.vts`, `.tel`, `.json`, `.tkey`, `.wav`) are handled together.
- The `.imu` and `.vts` files hold the camera's own timeline, not a calendar date, so they need no
  change.

!!! tip "Work on a copy"
    The tool edits files in place. Copy the card to your computer first and run it on the copy.

## What you get

- **One start time per take, to the second.** It is the time you give: the tool does not check it
  against anything, so the date is as accurate as your own record of when the take started.
- **A time for any frame, if you need one.** The frame times in the
  [`.vts` file](../data/file-formats.md#vts-frame-timestamps) count on the camera's own clock. Add a
  frame's time since the first frame to the start time you set.

## Know when the take started

The tool needs the real start time from you. Two simple ways to have it:

- **Note it.** Write down the time, to the second, when you start each recording.
- **Film a clock.** At the start of the take, hold a clock that shows seconds (a phone's clock will
  do) in front of the camera. Afterwards read the time off the video and subtract how far into the
  take that frame is.

## Steps

<ol class="steps" markdown>
<li markdown>[Install Trinet-tools](index.md#install).</li>
<li markdown>List the takes and the dates they carry now:

```bash
python scripts/set_recording_time.py /path/to/card/Trinet --list
```
</li>
<li markdown>Set the real start time of a take. Give any file of the take, or the folder plus `--take`:

```bash
python scripts/set_recording_time.py take0003_L.mp4 --start "2026-11-30 14:05:00"
python scripts/set_recording_time.py /path/to/card/Trinet --take recording4_1 --start "2026-11-30 14:05"
```
</li>
<li markdown>Check with `--list` again, or in your file browser or player.</li>
</ol>

## Times and time zones

Times are written `YYYY-MM-DD HH:MM` or `YYYY-MM-DD HH:MM:SS`. Without a zone they are in **this
computer's local time**. To give them in UTC or another zone:

```bash
python scripts/set_recording_time.py take0003_L.mp4 --start "2026-11-30 08:35" --utc
python scripts/set_recording_time.py take0003_L.mp4 --start "2026-11-30 14:05" --tz +05:30
python scripts/set_recording_time.py take0003_L.mp4 --start "2026-11-30 14:05:00+05:30"
```

`--list` shows every take's date in both local time and UTC. The date must be earlier than
6 February 2040.

## Many takes at once

**One time per take**: write a CSV with one line per take, `take,start`:

```text
take,start
take0001,2026-11-30 09:10:00
take0002,2026-11-30 11:42:30
```

```bash
python scripts/set_recording_time.py /path/to/card/Trinet --map times.csv
```

**Keep the spacing**: if the camera's clock was running but wrong (for example it started at
2021-01-01 12:00 when switched on), the gaps between takes are still right. Give the real start of
the **first** take and every take moves by the same amount:

```bash
python scripts/set_recording_time.py /path/to/card/Trinet --start "2026-11-30 09:10" --keep-spacing
```

This needs the takes' own dates to be later than 1980. For takes dated 1980, use `--map`.

## Options

| Option | Does |
|---|---|
| `--list` | Show the takes and their current dates, change nothing |
| `--start TIME` | The real start time of the take |
| `--take NAME` | Which take, when you give a folder with several takes |
| `--map CSV` | One start time per take, from a CSV |
| `--keep-spacing` | Move every take by the same amount, so the first starts at `--start` |
| `--utc`, `--tz +HH:MM` | The zone for times written without one (default: local) |
| `--dry-run` | Show what would change, write nothing |
| `--files-only` | Set the file dates only, leave the MP4 headers alone |

## Avoid it next time

Connect the camera to the Trinet app before a session and check **Camera settings → Camera clock**:
it should show the phone's time. A camera that keeps its time while switched off says so on that
card; otherwise sync it again each time it has been switched off.
