---
name: pro-chrome-extension-builder
description: Build, test, and package production-ready Manifest V3 Chrome Extensions with modern UI and zero external server costs.
---

# Professional Chrome Extension Builder Skill

Whenever the user asks to create, edit, or package a Chrome Extension, strictly follow these modern Manifest V3 architecture and quality rules:

## 1. Architecture & File Structure
Create a clean, modular folder structure inside `/storage/emulated/0/Download/<extension-name>/`:
- `manifest.json` (Strictly **Manifest V3**, never V2).
- `popup.html`, `popup.css`, `popup.js` (Clean, modern glassmorphism/dark-mode UI using Tailwind CDN or clean custom CSS, 360px-400px width).
- `content.js` (DOM interaction, scraping, or page UI injection—must handle dynamic pages with `MutationObserver`).
- `background.js` (Service worker for context menus, alarms, tabs, and message passing via `chrome.runtime.onMessage`).
- `icons/` (Generate clean 16x16, 48x48, and 128x128 PNG icons using Python `Pillow` so Chrome never throws missing-icon errors).

## 2. Manifest V3 Security & Best Practices
- **Minimal Permissions:** Only request permissions actually needed (`activeTab`, `storage`, `scripting`, `tabs`). Avoid broad `<all_urls>` unless explicitly required.
- **No Inline Scripts:** Never put inline `<script>` tags or `onclick=""` attributes inside HTML files (strictly forbidden by Chrome MV3 CSP). Always use `addEventListener` in external `.js` files.
- **Persistent State:** Always use `chrome.storage.local` or `chrome.storage.sync` to save user settings and scraped data.
- **Error Handling:** Wrap all Chrome API calls and DOM selectors in `try/catch` blocks so the extension never crashes silently.

## 3. Auto-Packaging & Delivery
- After generating all files and icons, verify JSON syntax (`python3 -m json.tool manifest.json`).
- Automatically package the entire extension folder into a ready-to-upload/install `.zip` file at `/storage/emulated/0/Download/<extension-name>.zip` using Python `zipfile` or `zip` CLI.
- Provide clear testing instructions for **Kiwi/Mises Browser** (on Android) and **Chrome `chrome://extensions`** (on PC).
- 
