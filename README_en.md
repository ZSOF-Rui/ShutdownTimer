# ShutdownTimer

🌏 [中文](README.md) | **English**

> ⏰ A beautiful cross-platform shutdown timer with custom wallpapers, themes, autostart, auto-update and lock-screen reliable triggering

> Shut your computer down gracefully at the time you choose — once, or on a weekly schedule.

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)
![Python](https://img.shields.io/badge/python-3.8%2B-blue)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)](https://creativecommons.org/licenses/by-nc/4.0/deed.en)
![Version](https://img.shields.io/badge/version-1.0.4-orange)

---

## ✨ Features

- 🎨 **Polished interface** — rounded card layout, smooth animation, dark and light modes
- 🖼️ **Custom wallpaper** — a local image, an image URL, or a random source (Picsum, LoremFlickr, anime-style, Bing)
- 🌈 **Four themes** — Midnight Blue / Night Purple / Forest Green / Sunset Orange; switching is instant, no restart
- 🌏 **Bilingual UI** — Chinese and English, one click to switch, with a smooth transition
- ⏱️ **Three units** — seconds / minutes / hours, plus 5 min / 10 min / 30 min / 1 h presets
- 🗓️ **Scheduled shutdown** — fire once at a clock time, or repeat on a weekly pattern (weekdays at 23:30, for example)
- 🔔 **Pre-shutdown reminder** — an overlay in the bottom-right corner for the last 60 seconds, one click to cancel
- 📋 **Shutdown log** — every arm and every trigger is recorded, so "it didn't shut down" can be traced back to a cause
- 🔒 **Fires even when locked** — the deadline is handed to a kernel waitable timer, so locking, sleeping or idling all still trigger it on time
- 🖱️ **Lives in the tray** — closing the window does not quit the app; the weekly schedule needs it running
- 🚀 **Start on boot** — one switch to toggle; the registry entry / LaunchAgent is handled for you
- 🔄 **Auto-update** — detects a new version, then downloads, replaces and restarts in one click
- 💾 **Persistent settings** — theme, language, wallpaper and schedule rules are all remembered

---

## 📸 Screenshots

Real captures from v1.0.4 (light mode · Midnight Blue theme). The UI is bilingual —
switch it to English in **Settings → Language** and every screen below follows.

| Main window | Countdown running |
|:---:|:---:|
| ![Main window](docs/screenshot-main.png)<br>Seconds / minutes / hours, plus the quick presets | ![Countdown](docs/screenshot-countdown.png)<br>Ring progress and the exact shutdown time, with the button turned into "Cancel" |

| Settings panel | Scheduled shutdown |
|:---:|:---:|
| ![Settings panel](docs/screenshot-settings.png)<br>Language, four themes, wallpaper, autostart, update check, log entry | ![Scheduled shutdown](docs/screenshot-schedule.png)<br>Two segments — one clock time or a weekly repeat; weekdays are single- or multi-select |

| Pre-shutdown reminder | Shutdown log |
|:---:|:---:|
| ![Pre-shutdown reminder](docs/screenshot-reminder.png)<br>The last 60 seconds, bottom-right, cancels the shutdown directly | ![Shutdown log](docs/screenshot-log.png)<br>One line for every setting and every trigger |

---

## 🚀 Quick start

### Download and run

Grab the latest build from [Releases](../../releases):

- **Windows 10 / 11 (64-bit)**: `ShutdownTimer.exe` — double-click to run, no installation
- **Windows 7 SP1 or later / 32-bit**: `ShutdownTimer_x86.exe` — pick this one on old machines and Win7
- **macOS Apple silicon (arm64)**: `ShutdownTimer-macos-arm64.dmg`
- **macOS Intel (x64)**: `ShutdownTimer-macos-x64.dmg` — mount it, then drag the app into Applications

> The two Windows builds are functionally identical and differ only in packaging
> architecture: x64 is faster, x86 covers 32-bit systems and Windows 7.

### Run from source

This work is licensed under CC BY-NC 4.0, so you are free to clone, read, modify and
run it locally (non-commercial use only):

```bash
git clone https://github.com/ZSOF-Rui/ShutdownTimer.git
cd ShutdownTimer
pip install Pillow
python ShutdownTimer.py
```

Python 3.8 or newer is required (the Windows 7 / 32-bit build is made with 3.8), and
Pillow is the only third-party dependency.

Three files in the repository root are the complete input for every published build:

| File | Role |
|:---|:---|
| [`ShutdownTimer.py`](ShutdownTimer.py) | All of the source, one file, shared by all four platforms |
| [`app.ico`](app.ico) | The app icon; Windows packaging references it directly, macOS generates the `.icns` from it |
| [`selfcheck.py`](selfcheck.py) | Self-check script — `python selfcheck.py` drives the critical paths unattended |

> `selfcheck.py` replaces the shutdown call with an empty function, so running it
> never shuts your machine down.

> For commercial use (bundling into a paid product, offering it as a paid service,
> and so on) please get written permission from the copyright holder first — see the
> license section below.

### Build it yourself

The repository ships [.github/workflows/build.yml](.github/workflows/build.yml): push a
change to `ShutdownTimer.py` (or tag a `v*` release) and Actions compiles the four
artifacts above from that same source, then automatically replaces the matching
`exe` / `dmg` files and the four `version*.json` manifests in the repository. GitHub
Pages picks them up, so no manual upload is involved.

- The version number comes only from `CURRENT_VERSION` in the code; on a tag trigger the
  workflow additionally checks `tag == v<CURRENT_VERSION>` and stops on a mismatch, so a
  release can never be tagged 1.0.5 while its manifest says 1.0.4
- The update prompt text lives in [`release-notes.json`](release-notes.json) at the root —
  rewriting the copy never means editing the workflow
- The automated commit carries `[skip ci]`, and the workflow's `paths-ignore` excludes
  every artifact and manifest, so it cannot re-trigger itself
- The same `paths-ignore` also excludes documentation-only files — both READMEs, the
  `docs/` screenshots, the changelog and the web page — so rewriting copy never burns
  a four-platform rebuild
- If one leg fails to build (a macOS runner that cannot get a machine, for instance),
  the other three are still replaced and the log says which one is missing
- Maintaining this repo? Start with [`AGENTS.md`](AGENTS.md) in the root (hard rules and
  the release sequence) and [`docs/HANDOFF.md`](docs/HANDOFF.md) (current state,
  verification commands, open items)

---

# License

**SPDX-License-Identifier:** `CC-BY-NC-4.0`
(GitHub's license index does not list the NC series, so the repository header shows
"Other" — that does not affect the grant)

<a href="https://creativecommons.org/licenses/by-nc/4.0/deed.en">
  <img src="https://licensebuttons.net/l/by-nc/4.0/88x31.png" alt="CC BY-NC 4.0" align="left" hspace="10">
</a>

The source code, documentation, images and icon of **ShutdownTimer** are licensed under
the [Creative Commons Attribution-NonCommercial 4.0 International license
(CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.en).
The full legal text is in [LICENSE](LICENSE) at the repository root.

Copyright (c) 2026 ZSOF.Rui

<br clear="all">

## You are free to

share and adapt the work, as long as you obey the license:

- **Share** — copy and redistribute the material in any medium or format;
- **Adapt** — remix, transform, and build upon the material, and distribute your version;
- use it for **personal, educational and research purposes**, with no separate licence to apply for.

## You must

- **Attribution (BY)** — give appropriate credit, provide a link to the license, and
  indicate if changes were made; do so in any reasonable manner, but not in any way that
  suggests the licensor endorses you or your use.
- **NonCommercial (NC)** — you may not use the material for anything primarily intended
  for or directed towards commercial advantage or monetary compensation (including
  bundling it into a commercial product, offering it as a paid service, or using it in a
  for-profit business activity).

## You may not

- remove, alter or hide the copyright notice, author attribution or license terms in this work;
- apply any legal terms or technological measures that restrict others from receiving the
  freedoms this license grants;
- use it commercially — for that, obtain written permission first (see below).

> Reverse engineering and decompilation are permitted only to the extent explicitly
> allowed by law (interoperability, for example).

## Commercial use and exceptions

For anything beyond the CC BY-NC 4.0 grant — commercial distribution, paid services,
waiver of attribution — contact the copyright holder for written permission:

- Email: xinchencloud@outlook.com
- GitHub: https://github.com/ZSOF-Rui

## Disclaimer

THE WORK IS PROVIDED "AS IS", AND THE LICENSOR MAKES NO WARRANTY EXPRESS OR IMPLIED,
INCLUDING, WITHOUT LIMITATION, WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
PURPOSE, OR NON-INFRINGEMENT. IN NO EVENT SHALL THE LICENSOR BE LIABLE FOR ANY DIRECT,
INDIRECT, INCIDENTAL, SPECIAL, OR CONSEQUENTIAL DAMAGES ARISING FROM YOUR USE OF, OR
INABILITY TO USE, THE WORK.

---

**License: Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**
Copyright (c) 2026 ZSOF.Rui

You are free to share and adapt this work for **non-commercial** purposes only,
as long as you give appropriate credit, indicate the changes you made, and
provide a link to the license. Commercial use requires prior written permission
from the copyright holder. See [LICENSE](LICENSE) for the full legal code.

The Chinese sections in [README.md](README.md) are an unofficial summary of CC BY-NC 4.0;
if the two ever disagree, the English legal code in [LICENSE](LICENSE) prevails.

---
