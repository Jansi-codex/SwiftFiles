# SwiftFiles

**A fast, modern, 100% offline File Explorer replacement for Windows 10 & 11.**
No accounts, no cloud lock-in, no telemetry, and no Administrator rights required.

---

## Download (`v0.9.2`)

Grab the latest build from **[Releases](../../releases/latest)**:

| Package | Size | Best For |
| --- | --- | --- |
| **`SwiftFiles_Setup.exe`** | `~29.4 MB` | Recommended — per-user install, optional Start-with-Windows tray mode, clean uninstall |
| **`SwiftFiles_v0.9.2_Portable.zip`** | `~41.3 MB` | Zero-install — extract anywhere and run `SwiftFiles.exe` |

- **OS:** Windows 10 / 11 (64-bit)
- **Install location:** `%LOCALAPPDATA%\Programs\SwiftFiles` (per-user, no Admin prompt)
- **SmartScreen note:** Because this release is not yet code-signed, Windows may show an *"Unknown publisher"* prompt on first run. Click **More info → Run anyway** if you trust the download.

---

## Why SwiftFiles?

| Feature | Windows File Explorer | SwiftFiles `v0.9.2` |
| --- | --- | --- |
| **Instant launch hotkey** | `Win+E` (cold start) | **`Win + Alt + E`** native hotkey + warm System Tray reopen |
| **Jump Save/Open dialogs** | Manual clicking | **`Ctrl + Alt + G`** Dialog Quick Switch (zero DLL injection) |
| **Offline PC-to-PC sharing** | Limited / requires network setup | Built-in **Nearby Share**, **Wi-Fi QR Code**, Bluetooth & Share Sheet |
| **Folder views** | Resets inconsistently | **List by default**, sticky **Grid** toggle, plus **per-folder overrides** |
| **File hashing & archive browsing** | Requires 3rd-party tools | Built-in **SHA-256 / MD5** Properties dialog & `.zip`/`.tar.*` browser |
| **Updates** | Tied to Windows Update | Silent background checks with **`Update Now`** / **`Later`** (installs on close) |
| **Privacy** | Connected OS telemetry | **100% offline**, zero tracking, zero ads |

---

## Key Features

### Speed & Daily Workflow
- **Warm System Tray mode:** Stays quietly ready in the background (with optional **Start with Windows** checked during setup) so **`Win + Alt + E`** brings SwiftFiles forward almost instantly.
- **Dialog Quick Switch (`Ctrl + Alt + G`):** Windows doesn't let third-party apps replace the system **Open / Save As** dialog safely, so pressing **`Ctrl + Alt + G`** (or using the tray menu) jumps any open Save/Open dialog straight to your active SwiftFiles folder without touching your clipboard.
- **Session Restore:** Reopens your previous tabs automatically on launch (toggleable under **⚙**).
- **Persistent List & Grid Views:** Starts clean in **List / Details** view. Switch to **Grid** and it stays that way until you change it—or pin a custom view for individual folders via **⚙ → Remember View for This Folder**.

### Built-In Offline Sharing (No Internet Needed)
- **Nearby Share:** Direct PC-to-PC transfers on the same LAN/hotspot with UDP discovery and SHA-256 integrity checks.
- **Local Wi-Fi QR Code:** Share files straight to a phone or tablet browser on your Wi-Fi/hotspot by scanning a QR code.
- **Windows Share Sheet & Bluetooth:** Integrated alongside LAN transfers, plus a clear offline/Airplane Mode banner with one-click Windows Settings shortcuts.

### Power-User Tools Included
- **Archive Browser:** Open and extract `.zip` and `.tar.*` archives directly inside SwiftFiles.
- **Themed Properties & Hashing:** Built-in SHA-256 and MD5 verification.
- **Fast Local Search & Transfers:** SQLite-indexed search with cached folder sizes and a pipelined multi-threaded transfer engine.
- **Network, Phone (MTP) & Recycle Bin Views:** Manage `\\server\share` paths, USB-connected phones, and deleted files in one interface.
- **Windows Account Card:** Automatically detects your signed-in Microsoft or local Windows account name, email, and avatar—no separate sign-in required.

### Smart Auto-Updates
- Checks GitHub Releases silently in the background using **ETag caching** (never spams your connection).
- Shows a subtle green glow dot on **⚙** and a **What's New** preview when an update is ready.
- Choose **`Update Now`** to install and restart immediately, or **`Later`** to download silently in the background (with `%` progress in the status bar) and auto-install cleanly when you close SwiftFiles.

### Personalization & Clean Uninstall
- **7 built-in themes** and multi-window support (**`Ctrl + N`**).
- **Reversible Default Folder Opener:** Toggle on/off under **⚙ → Set as Default Folder Opener** (per-user `HKCU`, no Admin rights).
- **Clean Uninstall:** Automatically removes registered folder/drive context-menu entries if you uninstall SwiftFiles.

---

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| **`Win + Alt + E`** | Open / bring SwiftFiles to front *(global, customizable via ⚙)* |
| **`Ctrl + Alt + G`** | Jump open Save/Open dialog to current folder *(global)* |
| **`Ctrl + K`** | Open Command Palette |
| **`Ctrl + N`** | Open a new window |
| **`Ctrl + T` / `Ctrl + W`** | New tab / Close tab |
| **`Ctrl + Shift + T`** | Reopen last closed tab |
| **`Ctrl + Tab` / `Ctrl + Shift + Tab`** | Switch next / previous tab |
| **`Ctrl + L` / `Alt + D` / `F4`** | Focus address bar |
| **`Ctrl + F` / `Ctrl + E`** | Focus search bar |
| **`Ctrl + \``** | Open Windows Terminal in current folder |
| **`Space`** | Quick Look preview on selected file |

You can view this list anytime inside the app under **⚙ → Shortcuts & What's New…**.

---

## Issues & Feedback

Found a bug or have an idea for the next release? Open a report in the **[Issues](../../issues)** tab.

---

*Copyright © SwiftFiles. All rights reserved. Binary distribution only.*
