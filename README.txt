FLIP A VERSE – VERSION 17

WHAT CHANGED
- Replaces the 12-verse random pool with the complete 66-book World English Bible Updated (WEBU) dataset (31,098 verses).
- Downloads the Bible data from a public CDN on first use (with a GitHub Raw fallback), then caches it on the device for subsequent offline use. The service worker preserves this Bible-data cache when app files are updated.
- Keeps the current app layout, tilt directions and tilt sensitivity.
- Keeps the existing Context, Meaning and Application sections.
- The 12 existing passages retain their expanded study notes. Other verses use transparent guided-reading prompts under the same three headings; these are not verse-specific scholarly commentary.

INSTALL / UPDATE
1. Extract this ZIP.
2. Upload every file in this folder to the root of the existing bible-verse-flip GitHub repository, replacing files with the same names.
3. Commit changes. GitHub Pages republishes the site automatically.
4. Open the website while online once so the complete Bible data can download and be cached.

DATA SOURCE
World English Bible Updated (WEBU), public-domain text. Dataset: ringletech/webu-open-bible, complete-bible.json. The dataset README identifies 31,098 verses and an October 28, 2025 content snapshot.

IMPORTANT
The first full-Bible download requires an internet connection. If it fails, the app displays the original 12 sample passages and tells the user the complete Bible is not yet loaded. Once cached successfully, the Bible data can be used offline on that device.
