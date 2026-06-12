# 📚 My Library

A personal book collection tracker (PWA). Works offline, installs on Android like a real app, and all data stays on your device — no account, no server, completely free.

## Features

- Add / edit / delete books — name, writer, publisher, genre, pages, price, notes
- Reading status: Not Started → Reading → Finished (tap the badge on any book to change)
- Search + filter by genre, writer, publisher, and status
- Stats: total books, total value (৳), total pages, reading progress, breakdowns by writer / genre / publisher
- Backup: export / import all data as a JSON file
- Offline-first — works without internet after the first visit

## Deploy free on GitHub Pages

1. Create a free account at [github.com](https://github.com) (if you don't have one).
2. Click **+** (top right) → **New repository** → name it `my-library` → keep it **Public** → **Create repository**.
3. Click **uploading an existing file**, drag in everything in this folder (`index.html`, `manifest.json`, `sw.js`, the `icons` folder), then **Commit changes**.
4. Go to **Settings → Pages** → under *Branch* choose `main` and `/ (root)` → **Save**.
5. After 1–2 minutes your app is live at: `https://YOUR-USERNAME.github.io/my-library/`

## Install on Android

1. Open the URL above in **Chrome** on your phone.
2. Tap the **⋮** menu → **Add to Home screen** (or **Install app**).
3. Done — it opens full-screen from its own icon and works offline.

## Backup reminder

Your books live only on your device. Use **Settings → Export Backup** inside the app once in a while and keep the JSON file somewhere safe (e.g. Google Drive).
