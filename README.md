<p align="center">
  <img src="app_icon.png" alt="FileOrganizer Logo" width="112" height="112" />
</p>

<h1 align="center">FileOrganizer for Windows</h1>

<p align="center">
  Fast, lightweight native Windows file organizer, Dual-Pane Explorer, Visual Rule Builder, Disk Map, Cloud Hub (Google Drive, OneDrive, Dropbox, FTP/FTPS/SFTP), Junk Cleaner, Safe Registry Cleaner, Startup Apps &amp; Memory Cleaner — with built-in 1-click Auto-Updater.
</p>

<p align="center">
  <a href="https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases/latest/download/fo-gui.exe">
    <img src="https://img.shields.io/badge/Download-fo--gui.exe%20(v0.2.0)-45C4B0?style=for-the-badge" alt="Download fo-gui.exe" />
  </a>
  <a href="https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases/latest">
    <img src="https://img.shields.io/badge/Release-v0.2.0-2B6CB0?style=for-the-badge" alt="Latest Release v0.2.0" />
  </a>
</p>

---

## Download (Windows x64)

- **Desktop App (GUI):** [Download `fo-gui.exe` (Latest — v0.2.0)](https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases/latest/download/fo-gui.exe)
- **Command-Line Tool (CLI):** [Download `fo-cli.exe` (Latest — v0.2.0)](https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases/latest/download/fo-cli.exe)
- **All Releases & Changelog:** [Releases Page](https://github.com/muhamadmaulanarizki/FileOrganizer-Download/releases)

> **1-Click Auto-Update:** Starting from `v0.1.3`, FileOrganizer automatically checks for new releases on launch and shows an in-app **Update Now** button (you can also check manually in **Settings → Check for Updates**).

---

## Highlights (v0.2.0)

- **Smart File Organizer, Visual Rule Builder & EXIF Photo Dates**
  - Build custom priority rules in **Settings → Custom Rules** (name contains, glob, extension, size, age, AND/OR) with a live **Test Rule** box — evaluated before built-in keywords and extensions.
  - Organize photos by **EXIF date taken** (`2026-11` or `2026/11`, with optional *Images & Videos only* mode).
  - Right-click any folder in Windows Explorer → **"Organize with FileOrganizer"** to jump straight to the preview (or **"Open in FileOrganizer"** to browse).
  - Preview-first organizing, persistent **Undo Journal**, real-time **Auto Radar**, and built-in **self-executable protection**.
- **Dual-Pane Explorer Pro, Disk Map & Weekly Report**
  - Dual-pane file browser with drag-and-drop and batch rename.
  - **Analytics → Disk Map:** interactive squarified folder treemap with click-to-drill-down, breadcrumbs, right-click open, Cancel, and session cache.
  - **Last 7 days** weekly activity card at the top of Analytics, plus Donut Chart, 2D Treemap, and BLAKE3 Duplicate & Empty-Folder Cleaner.
- **Cloud Hub & Direct FTP / FTPS / SFTP**
  - Connect Google Drive, OneDrive, Dropbox, Box, pCloud, and **FTP / FTPS / SFTP** servers with 1-click portable Cloud Engine (`rclone`) setup, cloud organize + undo, and cloud duplicate detection.
- **Junk Cleaner & Safe Windows Registry Cleaner**
  - Category-grouped junk scanner with safe defaults and Recycle Bin routing.
  - HKCU-by-default Registry Cleaner with **mandatory `.reg` backup** before every live fix and 1-click **Restore Backup**.
- **Memory Cleaner & Startup Apps Manager**
  - Mem Reduct-style RAM cleaner (live RAM % tray tooltip, optional UAC elevation for standby/modified lists, non-admin auto-clean).
  - **Startup apps** manager on the Memory page — toggle HKCU/HKLM Run keys & Startup folders in sync with Windows Task Manager (`StartupApproved`).
- **4 Themes, macOS-Style Window Frame & Kumo Mascot**
  - **Obsidian Dark**, **Ocean**, **Ember**, and **Porcelain Light** themes, toggleable **macOS-style title bar**, and **Kumo** — the animated cloud-spirit companion (toggleable under **Settings → Appearance → Show Kumo**).

---

## Jika Muncul Peringatan Windows SmartScreen

Karena aplikasi ini belum menggunakan sertifikat *Code Signing* berbayar, Windows terkadang menampilkan layar **"Windows protected your PC"** saat pertama kali dibuka:

1. Klik **More info** (Info selengkapnya) → klik **Run anyway** (Tetap jalankan).
2. *(Opsional)* Klik kanan `fo-gui.exe` → **Properties** → centang **Unblock** di bagian bawah → klik **OK**.

---

## Quick Start

1. Download **`fo-gui.exe`** dan jalankan langsung (portable, tanpa installer).
2. **Organize Folders:** Klik kanan folder di Explorer → **Organize with FileOrganizer**, atau buka folder di **Explorer** → klik **Organize** untuk melihat preview sebelum file dipindahkan.
3. **Custom Rules & Photo Dates:** Atur rule kustom di **Settings → Custom Rules** dan aktifkan **Use date taken for photos** di bawah **Organize into date subfolders**.
4. **Disk Map & Weekly Report:** Buka tab **Analytics** untuk ringkasan **Last 7 days** dan **Disk Map** treemap folder.
5. **Cloud / FTP, Junk, Registry, Memory & Startup Apps:** Kelola semuanya langsung dari sidebar tanpa installer tambahan.

---

## License

MIT License — see [LICENSE](LICENSE).
