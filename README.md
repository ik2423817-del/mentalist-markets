# Thabat — Patient Capital

A mobile-first markets dashboard, portfolio tracker and personal rules companion
(Saudi, US, gold, crypto). One page, no build step, installable as a phone app (PWA).

## Put it online (GitHub Pages)

1. On GitHub: **Settings → Pages**.
2. Source: **Deploy from a branch** → branch `main`, folder `/ (root)` → Save.
3. After a minute it is live at `https://ik2423817-del.github.io/mentalist-markets/`.

## Install it on your phone

- **iPhone (Safari):** open the link → Share → **Add to Home Screen**.
- **Android (Chrome):** open the link → menu ⋮ → **Install app**.

It then opens full-screen with its own icon, and the app shell works offline.
Live prices and charts need an internet connection.

## Files

- `index.html` — the whole app
- `manifest.webmanifest`, `icons/` — app name and icons for installing
- `sw.js` — service worker (offline app shell; market data always live)

Holdings are saved only in the browser on your device — use **Copy backup** in Portfolio to keep a copy.
