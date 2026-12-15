<h1 align="center">Cyberlink Director Suite 365 - Video, Photo, Audio, Color Editing for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Cyberlink Director Suite 365 - video editing suite, photo editing, audio mixer, color grading</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cyberlink Director Suite 365 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">▶️ Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://bobbybell93.github.io/cyberlink-director-suite-365/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added 360 degree keyframe interpolation for horizon leveling in PowerDirector, applied to imported equirectangular clips.
* Fixed a multi-cam sync drift that appeared after 40 minutes of continuous recording when camera clocks differed by more than two seconds.
* Improved timeline scrubbing on 4K and 8K projects with GPU accelerated preview, reducing average seek time during edits.
* Removed the legacy MPEG-2 export preset from the ColorDirector output list, as H.264 and HEVC now cover the same targets.
* Updated the audio noise reduction engine to separate speech from room tone in clips recorded below 44.1 kHz.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Multi-cam sync fix, 360 keyframe interpolation, faster 4K scrubbing |
| 2025.4 | 2025-11-19 | HEVC 10-bit export, keyframe easing presets, audio stem repair |
| 2025.3 | 2025-09-08 | Color match across clips, LUT import fixes, timeline zoom defaults |
| 2025.2 | 2025-06-24 | Photo RAW pipeline update, batch watermark export, mixer presets |
| 2025.1 | 2025-04-02 | Suite-wide project sharing, new 360 viewer, proxy generation options |
​
## Core features

* Edit video on an unlimited-track timeline in PowerDirector with multi-cam, 360 degree, and keyframe controls.
* Retouch photos in PhotoDirector with RAW support, content-aware object removal, and batch export presets.
* Mix multi-track audio in AudioDirector with noise reduction, stem separation, and loudness normalization.
* Grade footage in ColorDirector using per-clip curves, scope views, and LUT import and export.
* Share project assets between all four applications without leaving the suite.
* Render to H.264, HEVC, and 360 degree output targets with proxy and hardware encoding options.
* Keep projects and media libraries in one folder structure for backup and migration.

## Migration from previous versions

Projects created in 2025.x open directly in 2026.2 with no conversion step, but the legacy MPEG-2 export preset is gone and any timeline marker referencing it must be reassigned to H.264 or HEVC. Custom LUT files previously stored inside the ColorDirector program folder now load from the user Documents path. Settings for the audio noise reduction profile moved to the suite-level preferences dialog.

Before upgrading, open Preferences and use Export Settings to write a backup of your current configuration, then store it outside the install directory. Install 2026.2 over the existing suite, and on first launch choose Import Settings to pull the backup in. Project files stay where they are and require no relinking. If you keep a custom folder of LUTs, copy it to the new Documents path after the import step.

## FAQ

### Can I open a 2025 project that used the old MPEG-2 export preset?

Yes. The timeline opens normally, but the missing preset appears as an unassigned output entry. Pick H.264 or HEVC in the production dialog to re-render.

### Where are my custom LUTs stored after this update?

ColorDirector now reads LUT files from the user Documents path instead of the program folder. Copy your old LUT folder there to make the files visible in the grading panel again.

### Do multi-cam projects need re-syncing after upgrading?

No. Existing sync points are preserved. The 2026.2 fix only changes how drift is calculated on new or re-synced clips.

### Can I run the 2026.2 suite alongside an older 2025 install?

Side-by-side installs are not supported because both share the same library database. Export your settings backup, remove the older version, then install 2026.2.

## Notes

Cyberlink, PowerDirector, PhotoDirector, AudioDirector, ColorDirector, and Director Suite are trademarks or registered trademarks of CyberLink Corp. in the United States and other countries. Windows is a trademark of Microsoft Corporation.

<!-- m:07d8447edb -->

