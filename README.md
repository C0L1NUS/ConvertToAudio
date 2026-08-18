# ConvertToAudio

Have you ever hated the hassle of going onto one of those converter sites to make your MP4s into audios, for use in editing or soundboards? Well I have too, and using these scripts you never have to again.

Adds a "Convert to Audio" entry to the Windows right-click menu. Extract MP3, M4A, WAV or FLAC from any video — or stream-copy the original audio track losslessly in about a second. No admin rights, no bloat, just ffmpeg and a registry key.

---

## Install

1. Download the latest release, unzip it anywhere (Downloads is fine — you can delete the folder afterwards).
2. Double-click **`install.cmd`**.
   - On Windows 11, use **`install (classic menu).cmd`** instead if you want the entry on the *main* right-click menu rather than buried under "Show more options".
3. SmartScreen may warn about the script — *More info → Run anyway*.

The installer copies itself to `%LOCALAPPDATA%\ConvertToAudio` and downloads a portable ffmpeg (~40 MB) if you don't already have one. **No admin rights, no system changes** — everything lives under your own user account.

## Use

Right-click any video → **Convert to Audio** → pick one:

| Option | What it does |
|---|---|
| **MP3 (320 kbps)** | Safe default. Plays on literally anything. Downmixes 5.1 to stereo. |
| **Original audio (fast, lossless)** | Copies the audio track out untouched — takes about a second, zero quality loss. Usually gives you an `.m4a`. |
| **M4A / AAC (256 kbps)** | Smaller than MP3 at the same quality. Apple-friendly. |
| **WAV** | Uncompressed. Big files. For editing. |
| **FLAC** | Lossless but compressed. |

The audio lands right next to the original file.

- **Never overwrites.** If `clip.mp3` already exists you get `clip (1).mp3`.
- **Batch-safe.** Select 30 videos and they queue one at a time instead of launching 30 ffmpegs and cooking your CPU.
- Keeps the source metadata/tags where the format supports it.
- A video with no audio track fails with a readable message and leaves no junk file behind.

Works on: mp4, mkv, avi, mov, webm, wmv, flv, m4v, mpg, mpeg, m2ts, mts, ts, 3gp, ogv, vob, divx, asf, rmvb, f4v, mxf.

## Uninstall

Double-click **`uninstall.cmd`**. Removes the menu entries, the bundled ffmpeg, the install folder, and restores the Windows 11 short menu if you changed it.

## What's inside

- `install.ps1` — registry keys + ffmpeg setup
- `convert.ps1` — the worker that actually calls ffmpeg
- `uninstall.ps1` — undoes all of it
- `*.cmd` — one-click wrappers so you don't have to fight PowerShell's execution policy

## Notes

- The menu is registered per-extension under `HKCU\Software\Classes\SystemFileAssociations\<ext>\shell\ConvertToAudio`, so it never touches `HKLM` and can't break your file associations.
- Windows 11's compact right-click menu hides legacy entries like this one. Use `install (classic menu).cmd`, or press Shift+F10, or click "Show more options".
- Requires Windows PowerShell 5.1, which ships with Windows 10 and 11.
- Want a different format or bitrate? Edit the `switch ($Format)` block near the top of `convert.ps1` — it's just ffmpeg arguments.
