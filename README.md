<p align="center">
  <img src="Assets/sgss-notepad-icon.png" alt="SGSS Notepad Icon" width="128" height="128" />
</p>

<h1 align="center">SGSS Notepad (Windows)</h1>

<p align="center">
  A free, open-source, privacy-focused Markdown note-taking and to-do application for Windows with encrypted notebooks, rich formatting, offline search, and multi-target synchronization.
</p>

<p align="center">
  <a href="https://github.com/Walusimbi-Leon/SGSS-Notepad-Windows/releases/latest"><strong>Download Latest Windows Installer</strong></a> ·
  <a href="https://github.com/Walusimbi-Leon/SGSS-Notepad-Android"><strong>SGSS Notepad for Android</strong></a> ·
  <a href="https://donate-to-sgss.pages.dev/"><strong>Donate / Support SGSS</strong></a> ·
  <a href="https://discord.gg/sRdgEJmDwp"><strong>Discord Community</strong></a>
</p>

---

## Overview

**SGSS Notepad** puts your notes, tasks, research, and attachments completely under your control. Every note is stored locally on your computer first, formatted in portable Markdown, and optionally protected with end-to-end encryption (E2EE) so only you can read your content.

- **Application ID:** `org.sgss.notepad`
- **Windows Installer GUID:** `7F3E2D1A-8B4C-4E91-9A25-6C0D8E4F1B37`
- **Platform:** Windows 10 / 11 (x64)
- **License:** GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)

---

## Features

### Rich Writing & Markdown Power
- **Dual Editor Modes:** Switch effortlessly between a **Markdown editor** (with live split preview) and a **Rich Text (WYSIWYG) editor**.
- **Full Markdown Support:** Headings, tables, task checklists, footnotes, code blocks with syntax highlighting, math expressions (KaTeX), and diagrams (Mermaid).
- **OCR & Attachments:** Attach images, PDFs, audio recordings, and arbitrary files directly to notes, with built-in PDF viewing and OCR text extraction.
- **Note History & Revisions:** Automatically save note snapshots so you can inspect and restore previous versions at any time.

### Organization & Productivity
- **Nested Notebooks & Sub-notebooks:** Organize projects, journals, and reference material in clear folder hierarchies.
- **Tags & Favorites:** Categorize notes across multiple notebooks with tags and quick-access favorites.
- **To-Do Lists & Alarms:** Create actionable checklists with due dates, reminders, and completion tracking.
- **Fast Full-Text Search:** Locate notes instantaneously by title, body text, tags, notebook, or creation/update date.
- **Internal Note Links & Backlinks:** Build a connected personal knowledge base across related notes.

### Privacy, Encryption & Sync
- **Offline-First Storage:** Works completely without an internet connection — your notes stay on your PC in an SQLite database.
- **End-to-End Encryption (E2EE):** Protect notes and attachments with strong client-side encryption before they ever leave your device.
- **Flexible Sync Targets:** Optionally synchronize across devices using Nextcloud, WebDAV, Dropbox, OneDrive, S3-compatible storage, or your local filesystem.
- **Open Export & Import:** Import from Markdown, HTML, ENEX (Evernote), and raw JEX archives; export cleanly as Markdown, HTML, PDF, or portable JEX backup archives.

### Customization & Extensibility
- **Themes & Custom CSS:** Built-in Light, Dark, Dracula, Solarized, and custom stylesheet support (`userstyle.css` & `userchrome.css`).
- **Plugins & Extensions:** Extend the editor and workspace with community plugins.
- **Keyboard Shortcuts:** Fully configurable hotkeys for fast, mouse-free note capture and navigation.
- **Multi-Language Interface:** Localized interface supporting dozens of languages worldwide.

---

## Download & Installation

1. Open the [Releases page](https://github.com/Walusimbi-Leon/SGSS-Notepad-Windows/releases/latest).
2. Download the latest **`SGSS-Notepad-Version-*.exe`** installer.
3. Run the installer and follow the setup wizard (supports choosing your preferred installation folder).

---

## Building from Source

### Prerequisites
- **Node.js** `>= 22.19` (Node 24 recommended)
- **Yarn** `4.17.0` (enabled via Corepack)
- **Python** `3.12+` & Visual Studio Build Tools (for native SQLite / keytar modules on Windows)

### Build Steps

```bash
git clone https://github.com/Walusimbi-Leon/SGSS-Notepad-Windows.git
cd SGSS-Notepad-Windows
corepack enable
yarn install --no-immutable
cd packages/app-desktop
yarn dist --x64 --publish=never
```

### Automated Releases

This repository includes a single manual GitHub Actions workflow (`.github/workflows/build-release-exe.yml`) that builds the Windows x64 NSIS installer on `windows-2025` and publishes it to GitHub Releases.

---

## Connect & Support SGSS

If you enjoy **SGSS Notepad**, please consider supporting development and connecting with the community:

- **Donate / Support Developer:** https://donate-to-sgss.pages.dev/
- **Amazon Author Page:** https://www.amazon.com/author/walusimbileon
- **GitHub:** https://www.github.com/Walusimbi-Leon
- **LinkedIn:** https://www.linkedin.com/in/walusimbileon
- **SGSS on LinkedIn:** https://www.linkedin.com/company/sgss-org
- **Join the community on Discord:** https://discord.gg/sRdgEJmDwp
- **Email:** walusimbileon2@gmail.com

---

## License

**SGSS Notepad** is free and open-source software licensed under the **GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)**. See the [LICENSE](LICENSE) file for full terms.
