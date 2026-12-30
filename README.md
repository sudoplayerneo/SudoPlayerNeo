# SudoPlayer Neo

<img width="1004" height="244" alt="controls-preview" src="https://github.com/user-attachments/assets/9f28622c-1432-4f17-8fc4-031496451397" />


**A modern Windows alternative to classic BS.Player — with automatic subtitle downloading across 67 languages, magnetic floating controls, and a high-performance `libmpv` playback engine.**

Built with **.NET 11 (WPF)** and **libmpv** for 64-bit Windows 10 & 11, **SudoPlayer Neo** brings back the fast, clutter-free detached-deck experience of classic desktop players while adding modern hardware decoding, full UTF-8 subtitle reliability, and zero ads or bloatware.

---

## Why SudoPlayer Neo?

### Classic Workflow, Modern Engineering
- **Detached Video Window & Magnetic Control Deck:** Enjoy a clean borderless-feeling video window paired with a compact control panel that magnetically snaps (docks) to your video window and remembers your preferred window positions.
- **Adaptive / Responsive Video Window:** Automatically adapts to each video's native aspect ratio and resolution, supports quick `50% / 100% / 150%` scaling, resolution presets, Always-on-Top pinning, and automatic **Fullscreen Pan-Scan** (removes black bars on ultrawide movies without stretching).
- **Powered by `libmpv` (x64):** Hardware-accelerated GPU playback for virtually every modern and legacy format (`.mkv`, `.mp4`, `.avi`, `.mov`, `.webm`, H.264, HEVC/H.265, AV1, FLAC, AC3, DTS, and more) with no external codec packs required.

### Automatic Online Subtitles — 67 Languages + Built-in YuBase
- **Automatic Subtitle Search:** When you open a movie or episode without a matching local or embedded subtitle, SudoPlayer Neo automatically searches online using an exact **64-bit movie hash** (with smart title/season/episode fallback).
- **67 Languages Worldwide:** Full support for **OpenSubtitles.com REST API v1** and **SubDL** (Bring Your Own free API Key — stored securely using **Windows DPAPI** local encryption), plus optional extended search.
- **Built-in YuBase (Ex-YU / Balkan Community Database):** Ready out of the box with **no login and no API key required** for **Bosnian, Croatian, Serbian, Slovenian, and Macedonian** (`bs`, `hr`, `sr`, `sl`, `mk`). Includes one-click bad-subtitle reporting directly from search results or the player menu.

### Smart Subtitle Engine & Built-in Subtitle Fixer
- **100% Clean UTF-8 & Codepage Handling:** Automatically handles UTF-8 and legacy encodings (`cp1250`, `cp1251`, etc.), preserving diacritics (`č, ć, ž, š, đ`), Cyrillic, and international scripts cleanly on Windows (saved as UTF-8 with BOM + CRLF).
- **One-Click Subtitle Fixer:** Clean common OCR glitches, spacing/punctuation errors, empty/symbol lines, overlapping timestamps, and automatically split/rebalance overly long lines — right inside the player.
- **Full Styling & Sync Control:** Customize font family, scale, colors, outline, shadow, background box, vertical position, and live timing delay (`±0.1s / ±1s`).

### Complete Desktop Player Feature Set
- **Video:** Aspect ratio switching, rotation (`0° / 90° / 180° / 270°`), deinterlacing, frame-by-frame stepping, playback speed (`0.25x–4.0x`), and instant screenshots.
- **Audio:** Audio normalization, equalizer presets, volume boost up to **200%**, multi-track switching, and live audio delay (`±50 ms`).
- **Usability:** Dockable Playlist window, Recent Files & optional Resume Playback, fully customizable **Keyboard Shortcuts**, **4 built-in themes** (`Cyan`, `Teal`, `Dark`, `Silver`), and **English / Bosnian** UI localization.

---

## Privacy & Clean Install
- **No ads, no telemetry, no bundled software.**
- **Respects your OS:** Never hijacks Windows file associations automatically (registers cleanly under *"Open with"*).
- **Local secret encryption:** Optional OpenSubtitles / SubDL credentials are encrypted locally via Windows DPAPI (`CurrentUser`) and never stored in plain text.
- **Strictly anonymous sharing:** Optional community subtitle sharing to YuBase is opt-in and sends only the 64-bit movie hash, file size, anonymous release filename, language code, and verified `.srt` text — never local paths or usernames.

---

## Download & Installation

Get the latest Windows x64 build from **[GitHub Releases](../../releases/latest)** or **[sudoplayer.org](https://sudoplayer.org)**:

- **Windows Installer (`Setup.exe`):** Installs cleanly to `C:\Program Files\SudoPlayer Neo` and stores user settings in `%AppData%`.
- **Portable (`win-x64-portable.zip`):** Extract anywhere and run — stores settings right next to the `.exe` (no installation required).

### System Requirements
- Windows 10 or Windows 11 (64-bit / x64)
- Self-contained `.NET 11` runtime + `libmpv` included (no extra runtime or codec installs needed)
