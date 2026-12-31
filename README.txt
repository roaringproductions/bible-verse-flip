FLIP A VERSE — NO TILT BUTTONS UPDATE

Upload every file in this folder to the ROOT of your existing GitHub repository:
https://github.com/len2812/bible-verse-flip

Files:
- index.html: removes New verse, Explain and Enable tilt buttons. Phone movement is the primary interaction.
- manifest.webmanifest: standalone app name, icon and display settings
- service-worker.js: updated cache version so installed copies refresh
- icon-192.png, icon-512.png: app icons
- apple-touch-icon.png: iPhone home-screen icon

After committing the files, GitHub Pages updates the existing address:
https://len2812.github.io/bible-verse-flip/

ANDROID:
Open the site in Chrome. Tilt listening starts automatically on browsers that do not require a permission prompt. Install from Chrome's menu if desired.

IPHONE:
iOS requires a user gesture before motion permission can be requested. There is no separate Enable Tilt button: open the page and tap the verse card once, then allow motion access if prompted. After that, use only physical phone tilts.

INTERACTION:
- Tilt right: show a new random verse.
- Tilt left: show the explanation for the current verse.
- Manual New verse / Explain buttons have been removed.
- No dedicated Enable tilt button.

The prototype still contains 12 sample verses. This update does not yet add the full Bible text.

APP TITLE UPDATE: The browser title, home-screen name and displayed app heading have been changed to “Flip A Verse”. The service-worker cache version has also been updated so devices can fetch the new files.
