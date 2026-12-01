<p align="center">
  <img src="app_icon.png" alt="FileOrganizer Logo" width="112" height="112" />
</p>

<h1 align="center">FileOrganizer for Windows</h1>

<p align="center">
  Fast, lightweight native Windows file organizer, Dual-Pane Explorer, Cloud Hub (Google Drive, OneDrive, Dropbox, FTP/FTPS/SFTP), Junk Cleaner, Safe Registry Cleaner, and Memory Cleaner — with built-in 1-click Auto-Updater.
</p>

<p align="center">
  <a href="https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases/latest/download/fo-gui.exe">
    <img src="https://img.shields.io/badge/Download-fo--gui.exe%20(v0.1.9)-45C4B0?style=for-the-badge" alt="Download fo-gui.exe" />
  </a>
  <a href="https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases/latest">
    <img src="https://img.shields.io/badge/Release-v0.1.9-2B6CB0?style=for-the-badge" alt="Latest Release v0.1.9" />
  </a>
</p>

---

## Download (Windows x64)

- **Desktop App (GUI):** [Download `fo-gui.exe` (Latest — v0.1.9)](https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases/latest/download/fo-gui.exe)
- **Command-Line Tool (CLI):** [Download `fo-cli.exe` (Latest — v0.1.9)](https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases/latest/download/fo-cli.exe)
- **All Releases & Changelog:** [Releases Page](https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases)

> **1-Click Auto-Update:** Starting from `v0.1.3`, FileOrganizer automatically checks for new releases on launch and shows an in-app **Update Now** button (you can also check manually in **Settings → Check for Updates**).

---

## Highlights (v0.1.9)

- **Smart File Organizer & Auto Radar**
  - Preview-first organizing by extension, priority keywords, deep text scan, large-file isolation, and `yyyy-MM` date subfolders, backed by a persistent single-file or full-batch **Undo Journal**.
  - Real-time **Auto Radar** watcher with download-stability backoff and built-in **self-executable protection** (running `fo-gui.exe` directly from `Downloads` never moves itself).
- **Dual-Pane Explorer Pro & Storage Analytics**
  - Dual-pane file browser with drag-and-drop, batch rename, live rule tester, disk overview, interactive donut chart, 2D storage treemap, and BLAKE3 exact duplicate & empty-folder scanner.
- **Cloud Hub & Direct FTP / FTPS / SFTP**
  - Connect Google Drive, OneDrive, Dropbox, Box, pCloud, and **FTP / FTPS / SFTP** servers. Includes 1-click portable Cloud Engine (`rclone`) setup, cloud organize with undo, and cloud duplicate detection.
- **Junk Cleaner & Safe Windows Registry Cleaner**
  - Category-grouped junk scanner (temp, logs, backups, caches, OS junk, empty, old, duplicates, build artifacts) with safe defaults and Recycle Bin routing.
  - HKCU-by-default Registry Cleaner with **mandatory `.reg` backup** before every live fix and 1-click **Restore Backup**.
- **Memory Cleaner (Mem Reduct-style)**
  - Live RAM, page file, and system file cache telemetry, system tray live RAM % tooltip + **Clean memory** shortcut, optional UAC elevation for standby/modified lists, and non-admin background auto-clean (threshold % & interval).
- **4 Themes, macOS-Style Window Frame & Kumo Mascot**
  - Switch between **Obsidian Dark**, **Ocean**, **Ember**, and **Porcelain Light** (with *Reduce motion* support).
  - Custom **macOS-style title bar** with Windows 11 rounded corners & borderless edge resize (toggleable anytime in **Settings**).
  - **Kumo**, an original animated cloud-spirit companion that reacts to background tasks, toasts, and idle state (toggleable in **Settings → Appearance → Show Kumo**).

---

## Jika Muncul Peringatan Windows SmartScreen

Karena aplikasi ini belum menggunakan sertifikat *Code Signing* berbayar, Windows terkadang menampilkan layar **"Windows protected your PC"** saat pertama kali dibuka:

1. Klik **More info** (Info selengkapnya) → klik **Run anyway** (Tetap jalankan).
2. *(Opsional)* Klik kanan `fo-gui.exe` → **Properties** → centang **Unblock** di bagian bawah → klik **OK**.

---

## Quick Start

1. Download **`fo-gui.exe`** dan jalankan langsung (portable, tanpa installer).
2. **Organize Folders:** Buka folder di **Explorer** → klik **Organize** (atau lewat **Manual Sweep** → preview dulu → klik **Apply**). Klik **Undo** kapan saja untuk mengembalikan file.
3. **Connect Cloud / FTP:** Buka **Cloud Hub** → klik **Connect Cloud** (atau pilih **FTP / FTPS / SFTP**). Jika `rclone` belum terpasang, klik **Install Cloud Engine** (1 klik).
4. **Junk, Registry & Memory:** Gunakan tab **Junk Cleaner** (file sampah & Registry dengan backup `.reg` otomatis) dan tab **Memory** untuk pantau dan bersihkan RAM.

---

## License

MIT License — see [LICENSE](LICENSE).
