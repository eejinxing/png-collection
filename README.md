# PNG — My Collection

An offline-first photo and account-name collection for a single device. No backend, analytics, external fonts, or uploads. The page starts empty with an Add Photo tile.

## Host on GitHub Pages

1. Create a GitHub repository. Do not commit any real collection backups or personal photos.
2. Put `index.html`, `manifest.webmanifest`, `sw.js`, and the three icon PNG files at the published root. Enable GitHub Pages in the repository settings using that branch/root.
3. Open the HTTPS Pages URL in Safari on iPhone. Share → Add to Home Screen → Open as Web App. Open the installed web app once while online, then test it in Airplane Mode.

GitHub Pages usually makes the app shell publicly accessible, not privately access-controlled. Each browser profile/device stores its own collection using IndexedDB; records are not uploaded. Anyone with the link can open their own empty collection. Anyone with access to an unlocked device/profile can potentially access its local data. There is no login or encryption layer in this prototype.

## Usage

- Add photo → select from photo library or take a photo → enter Account name → save.
- Photos show the account name in the top-left corner. The Add tile follows saved photos.
- Switch between grid and larger list layout. Pinch gestures over the gallery also attempt to switch layouts on touch screens; the two layout buttons are the reliable fallback.
- Tap a photo to edit its name, change its image, or delete it.
- Search by account name.
- Use the three-dot menu to export/import a JSON backup, including photo data. Keep backup files private. Local browser storage can be cleared or become unavailable; backups are important.

## Offline

The service worker caches the app shell after installation on a supported HTTPS origin; photos are stored in IndexedDB. The initial load and installation require connectivity. iPhone Safari behavior, camera file support, and storage persistence vary by device and software version. This prototype has not been tested on a physical iPhone. HEIC/HEIF support depends on the browser; use JPEG, PNG, or WebP if a photo cannot be displayed.
