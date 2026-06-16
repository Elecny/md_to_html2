# AGENTS.md — md_to_html

Single-file client-side Markdown preview app. No build tools, no package manager, no tests.

## How to use

- Open `index.html` in a browser served via HTTP (e.g. `python3 -m http.server`).
- Requires Chrome or Edge — uses the File System Access API (`showDirectoryPicker`), which does not work with `file://`.
- External dependency loaded from CDN: `marked.js` (`marked.min.js`).

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Ctrl+O` | Open folder |
| `Ctrl+W` | Close current tab |
| `Ctrl+Tab` | Cycle through open tabs |

## Architecture

- Single `index.html` — all HTML, CSS, and JS in one file.
- Entrypoint: inline `<script>` block at line ~581.
- Markdown rendering: `marked.parse(md, { breaks: true })`.

## Constraints

- No server-side code — everything runs in the browser.
- No persistent storage — file edits are in-memory only.
- Limited to text files and common binary types (images, PDFs, etc.).
- At most 20 files open simultaneously.
