# PNG — My Collection

An offline-first photo and account-name collection for a single device. No backend, analytics, external fonts, or uploads. The page starts empty with an Add Photo tile.

## Host on GitHub Pages

1. Create a GitHub repository. Do not commit any real collection backups or personal photos.
2. Put `index.html`, `manifest.webmanifest`, `sw.js`, and the three icon PNG files at the published root. Enable GitHub Pages in the repository settings using that branch/root.
3. Open the HTTPS Pages URL in Safari on iPhone. Share → Add to Home Screen → Open as Web App. Open the installed web app once while online, then test it in Airplane Mode.

GitHub Pages usually makes the app shell publicly accessible, not privately access-controlled. Each browser profile/device stores its own collection using IndexedDB; records are not uploaded. Anyone with the link can open their own empty collection. Anyone with access to an unlocked device/profile can potentially access its local data. There is no login or encryption layer in this prototype.

## Usage

- Add photo → select from photo library or take a photo → enter Account name → save.
- Photos show the account name below the image. The Add tile follows saved photos.
- Switch between Grid, Large and XL layouts with the three controls. In the gallery, pinch outward for larger tiles or inward for smaller ones.
- Tap a photo to open the full-screen viewer. Use its zoom and navigation controls, or tap Edit to rename, replace or delete the photo.
- Search by account name.
- In the three-dot menu, choose Export all → Save backup file to keep one JSON file with all photos and account names. On iPhone, choose Save to Files in the share sheet if available, or look in Files → Downloads. Use Import backup to restore editable photos. Existing items with the same ID are kept, not overwritten. Keep this file private and do not commit it to GitHub.

## Offline

The service worker caches the app shell after installation on a supported HTTPS origin; photos are stored in IndexedDB. The initial load and installation require connectivity. iPhone Safari behavior, camera file support, and storage persistence vary by device and software version. This prototype has not been tested on a physical iPhone. HEIC/HEIF support depends on the browser; use JPEG, PNG, or WebP if a photo cannot be displayed.
