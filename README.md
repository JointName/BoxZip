# BoxZip

**Version 1.0.0**

[English](README.md) · [中文](README.zh-CN.md)

A lightweight, portable archive browser for Windows. A single self-contained EXE — no installer, no external runtime — with the 7-Zip 26.06 engine built in.

> Source code is not published in this repository; releases ship the compiled `BoxZip.exe` only.

![Windows](https://img.shields.io/badge/Windows-10%20/%2011-0078D6)
![.NET Framework](https://img.shields.io/badge/.NET-Framework%204.x-512BD4)
![Status](https://img.shields.io/badge/status-preview-512BD4)

## Screenshots

> Place screenshots under `screenshots/` and reference them here.

| Main window | Compress dialog |
| --- | --- |
| _to be added_ | _to be added_ |

## Features

- **Explorer-style sidebar** — favorite folders (customizable), Desktop, Downloads, Documents, This PC, and all local drives. Single click expands/collapses a folder; double click opens it in the list.
- **In-archive image preview** — reads directly from the archive stream without extracting to disk; shows dimensions and size. Double-click opens the system image viewer.
- **Drag & drop extraction** — drag files to a sidebar folder, the desktop, or any Explorer window to extract. Drag the whole archive out to unpack it into a same-named folder.
- **Batch extraction** — select several archives at once; each is unpacked into its own `archive-name\` folder, with a success/failure summary at the end.
- **Encrypted archives** — prompts for a password; canceling produces no leftover partial files. Supports password encryption and header encryption (7z).
- **Independent progress window** — compression/extraction run in a background progress window; the main UI stays responsive and large archives can be canceled midway.
- **8 interface languages** — Simplified Chinese, Traditional Chinese, English, Japanese, Korean, German, French, Russian; follows system locale by default.
- **Single-file portable** — engine, icons, and translations are embedded and released to a temp folder on first run; nothing is written to system directories.

## Quick start

1. Download the latest `BoxZip.exe` from [Releases](../../releases).
2. Double-click to run. No installation and no separate runtime are required (.NET Framework 4.x ships with Windows 10/11).
3. Open an archive directly, or drag an archive / files into the window.

> To make BoxZip the default app for double-click and to add Explorer context-menu entries, enable file association and the context menu in **Settings** (current-user level, reversible at any time).

## Supported formats

| Category | Formats |
| --- | --- |
| Can open / extract | 7z · zip · zipx · rar · tar · gz · tgz · bz2 · xz · cab · iso · wim · split archives (.001) |
| Can create | 7z · zip · zipx · exe (self-extracting) · tar · tgz · gz · bz2 · xz |

## Known limitations

- **A portable build cannot take over formats already claimed by another archiver.** Windows 10/11 records the default handler for each extension in a protected `UserChoice` key. Only a proper installer that participates in install/uninstall bookkeeping can rewrite it. BoxZip is a single portable EXE, so it can only write per-user associations; if WinRAR, Bandizip, 7-Zip, etc. already owns `.7z`/`.zip`, Windows keeps using that program. Either clear the association in that program, or point the extension at BoxZip via **Settings → Default apps**. Formats that were never claimed are unaffected.
- **RAR is read-only** for rename/update unless WinRAR is installed (its command line is used).
- Extracting into `C:\Windows`, `C:\Program Files` and similar protected folders is refused by Windows UAC. Extract to a user folder instead.

## License and third-party notices

- The GUI of BoxZip is an independent, closed-source application.
- The bundled `7z.exe`, `7z.dll`, and `7z.sfx` are official **7-Zip** builds, Copyright © 1999–2025 Igor Pavlov. They are redistributed under the **GNU LGPL** (with the unRAR restriction and BSD clauses for some code). The full license text is in [`res/7-Zip-License.txt`](res/7-Zip-License.txt).
- **RAR archives are supported for extraction only.** This project does not include, modify, or reimplement the RAR compression algorithm. Writing back to a RAR archive (rename/update) relies on WinRAR being installed on the user's system.
- This project is not affiliated with or endorsed by 7-Zip, Igor Pavlov, Bandizip, or WinRAR.

## Disclaimer

This software is provided "as is", without warranty of any kind, express or implied. Use at your own risk.
