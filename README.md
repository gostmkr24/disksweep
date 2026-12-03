# DiskSweep

**Find duplicate files and the files eating your disk space — on Windows, in one click.**

[![Release](https://img.shields.io/github/v/release/gostmkr24/disksweep?color=blue)](https://github.com/gostmkr24/disksweep/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/gostmkr24/disksweep/total)](https://github.com/gostmkr24/disksweep/releases)
[![Stars](https://img.shields.io/github/stars/gostmkr24/disksweep?style=flat)](https://github.com/gostmkr24/disksweep/stargazers)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078d4)](#)
[![License](https://img.shields.io/badge/license-freeware%20%2B%20paid%20pro-lightgrey)](LICENSE)

<p align="center">
  <img src="docs/shot-main.png" alt="DiskSweep window with duplicate groups" width="820">
</p>

DiskSweep is a single portable `.exe` (≈29 MB, no installer, no admin rights) that answers one question:
**where did my disk space go, and which of these files are copies?**

- **Duplicates by content, not by name** — SHA-256 of file contents, so `IMG_2841.jpg` and `IMG_2841 (1).jpg` are found even if renamed or moved.
- **Largest files first** — the 20 biggest files usually explain most of the loss.
- **Deletes to the Recycle Bin** — nothing is lost forever, one copy always stays in a group.
- **Works offline** — no account, no cloud, no telemetry of file names or paths.

[**Download DiskSweep.exe**](https://github.com/gostmkr24/disksweep/releases/latest/download/DiskSweep.exe) · [Landing page](https://gostmkr24.github.io/disksweep/) · [Русская версия](README.ru.md)

---

## Free vs Pro

| | Free | Pro — 199 RUB once |
|---|---|---|
| Full scan (duplicates + largest files) | ✅ | ✅ |
| Delete files | ✅ up to 50 per run | ✅ unlimited |
| Largest-file list | ✅ first 20 | ✅ all |
| Export report to CSV | — | ✅ |
| Auto-select copies in every group | — | ✅ |
| Price | 0 | 199 RUB one-time, no subscription |

Key is generated for your **Install ID** (License tab) and checked offline — the program never needs the network.
Buy and receive the key in the Telegram bot: [@disksweep_ru_bot](https://t.me/disksweep_ru_bot).

## How it works

1. Pick a folder (or a whole drive) and a minimum file size.
2. DiskSweep groups files by size, then hashes candidates and groups them by content hash.
3. You see groups of identical files and the total reclaimable size.
4. Keep one copy per group by default, delete the rest to the Recycle Bin.

<p align="center">
  <img src="docs/shot-lic.png" alt="License tab with Install ID" width="640">
</p>

## Privacy

The only thing sent outside is an anonymous counter: a random 10-character install ID, the version,
and an event name (`install`, `run`, `scan_start`, `scan_done`, `delete`, `pay_click`).
No file names, no paths, no content, no hardware IDs. A local copy is kept in
`%LOCALAPPDATA%\DiskSweep\events.log`.

## FAQ

**Will my files disappear?**
No. Deletion goes to the Windows Recycle Bin, so it can be undone until the bin is emptied.

**Does it need administrator rights?**
No. It runs as a normal user and skips folders it cannot read.

**How fast is it?**
Hashing is single-threaded on purpose (predictable I/O). A photo library of ~50 GB scans in a few minutes;
hundreds of thousands of small files take longer. A progress bar and a Cancel button are always available.

**Antivirus flags it?**
A PyInstaller one-file exe is unsigned, so SmartScreen may show "unknown publisher" on first run:
*More info → Run anyway*. The build is reproducible from `src/disksweep.py`.

**Why not just use WinDirStat / fclones?**
They are great at their job, but they are either read-only or command-line. DiskSweep is one window:
find duplicates → see reclaimable space → delete in two clicks.

## Build from source

```
python build/prepare.py
python -m PyInstaller --noconfirm --onefile --windowed --name DiskSweep ^
  --icon build/icon.ico --version-file build/version.txt --distpath dist ^
  --workpath build/temp --specpath build build/disksweep_build.py
python src/test_logic.py     # 18 checks
```

Python 3.12 + tkinter, no third-party runtime dependencies.

## Project

- `src/disksweep.py` — the application
- `src/test_logic.py` — 18 logic checks
- `build/` — icon, version info, build scripts
- `docs/` — landing page served by GitHub Pages

---

**If DiskSweep saved you a few gigabytes — a star costs one click and helps other people find it.**

[![Star History Chart](https://api.star-history.com/svg?repos=gostmkr24/disksweep&type=Date)](https://star-history.com/#gostmkr24/disksweep&Date)
