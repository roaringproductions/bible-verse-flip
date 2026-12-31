FLIP A VERSE — CROSS-PLATFORM PWA UPDATE

This update removes the separate Enable Phone Flip button and starts motion detection automatically wherever the browser permits it.

IMPORTANT PLATFORM LIMITATION
- Android browsers such as Chrome normally start Device Orientation listening when the app opens.
- iPhone/iPad Safari requires a user gesture before it will grant motion-sensor permission. On iPhone, the app therefore requests permission on the first tap anywhere on the screen. This is an Apple/browser restriction; a website cannot silently bypass it.
- After the iPhone permission is granted, use physical tilts only. There is no separate tilt-enable button.

INSTALL / UPDATE
1. Extract this ZIP.
2. Open the folder named flip-a-verse-pwa.
3. Upload every file inside that folder to the ROOT of your existing GitHub repository (the same place as index.html), replacing files with matching names.
4. Commit the changes to the main branch.
5. Wait for GitHub Pages to publish, then fully close and reopen the installed app or refresh the website.

The service worker cache version has been raised to v5 so the updated page replaces the old cached version.

Files:
- index.html
- manifest.webmanifest
- service-worker.js
- icon-192.png
- icon-512.png
- apple-touch-icon.png

The sample verse collection remains unchanged in this update. This update only changes motion activation and cache refresh behaviour.
