# ReMarkable Notes

A minimal, searchable notes app for your ReMarkable tablet exports. Built as a single HTML file — no server, no dependencies, no complexity.

![ReMarkable Notes App](screenshot.png)

## Features

- **📥 Sync PDFs** — Import your ReMarkable PDF exports with one click
- **🔍 Full-text Search** — Find any note instantly (⌘K / Ctrl+K)
- **🖼️ Visual Thumbnails** — See page previews in the notes list
- **📁 Auto-categorization** — Automatically groups notes into Projects, Daily Notes, Reviews, etc.
- **🔎 Zoom Preview** — Click any page image to view fullscreen
- **💾 Persistent Storage** — Notes are saved locally in your browser
- **🎨 Minimal UI** — Clean, Apple Notes-inspired interface

## Quick Start

1. **Download** `index.html` to your computer
2. **Open** the file in your browser (Chrome, Firefox, Safari, Edge)
3. **Click** "Sync PDFs" and select your ReMarkable PDF exports
4. **Search** and browse your notes!

## How It Works

The app uses [PDF.js](https://mozilla.github.io/pdf.js/) to:
1. Parse your PDF files directly in the browser
2. Extract text content for searching
3. Render page thumbnails and previews
4. Store everything in localStorage for persistence

No data ever leaves your computer.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘K` / `Ctrl+K` | Focus search |
| `Escape` | Clear search / Close image modal |

## ReMarkable Export Tips

To export your notes from ReMarkable:

### Option 1: ReMarkable Desktop App
1. Open the ReMarkable desktop app
2. Right-click on a notebook
3. Select "Export" → "PDF"
4. Save to a folder on your computer

### Option 2: ReMarkable Cloud (my.remarkable.com)
1. Go to [my.remarkable.com](https://my.remarkable.com)
2. Navigate to "My files"
3. Select and download notebooks as PDF

### Option 3: Email Export
1. On your ReMarkable tablet, select a notebook
2. Tap Share → Email
3. Send to yourself and download the PDF attachment

## Tech Stack

- Vanilla HTML/CSS/JavaScript
- [PDF.js](https://mozilla.github.io/pdf.js/) for PDF parsing
- localStorage for data persistence
- No build tools, no frameworks, no server required

## Privacy

All processing happens locally in your browser. Your notes are stored in localStorage and never sent to any server.

## License

MIT License — feel free to use, modify, and share.

## Author

Built with [Claude](https://claude.ai) Cowork mode.

---

If you find this useful, give it a ⭐ on GitHub!
