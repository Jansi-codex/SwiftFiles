# SwiftFiles

**SwiftFiles** (`v0.9.0`) is a lightweight, 100% offline Windows File Explorer replacement. No accounts, no cloud requirement, and no telemetry.

## Download

Go to **[Releases](../../releases/latest)** and download **`SwiftFiles_Setup.exe`** (`~29 MB`).

- **OS:** Windows 10 / 11 (64-bit)
- **Install:** Per-user under `%LOCALAPPDATA%\Programs\SwiftFiles` (no Administrator rights required)
- **SmartScreen note:** Because this release is not yet code-signed, Windows may show an *"Unknown publisher"* prompt on first run. Click **More info → Run anyway** if you trust the download.

## Key Features

- **Offline File Sharing (No Internet Needed):** Direct PC-to-PC **Nearby Share** (UDP discovery + TCP with SHA-256 verification), **Local Wi-Fi (QR Code)**, Windows Share Sheet, and Bluetooth send/receive.
- **Built-in Tools:** Archive browser (`.zip`, `.tar.*`), themed Properties dialog with SHA-256/MD5 hashing, Network (`\\server\share`) browser, MTP phone view, and Recycle Bin view.
- **Fast Local Search & Transfers:** Cached folder sizes, SQLite local search, and a pipelined multi-threaded transfer engine.
- **Personalization:** Multi-window (`Ctrl+N`), 7 built-in themes, and reversible per-user folder/drive context-menu integration.

## Issues & Feedback

Found a bug or have a feature request? Open an issue in the **Issues** tab.

---
*Copyright © SwiftFiles. All rights reserved. Binary distribution only.*
