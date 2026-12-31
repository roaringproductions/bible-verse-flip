FLIP A VERSE — VERSION 21

This update keeps the existing Flip A Verse design, title/tagline, circular tilt indicators, left/right actions, and reduced tilt sensitivity.

EXPLANATION UPGRADE
- Removes generic Context / Meaning / Application prompts for the full Bible.
- Keeps the original detailed study notes for the original sample passages.
- For other passages, retrieves verse-specific notes from Tyndale Open Study Notes, John Gill, Matthew Henry, Jamieson–Fausset–Brown, and Adam Clarke where available.
- Builds Context from available book/chapter introductions and surrounding verses.
- Shows verse-specific commentary under Meaning.
- Builds Application from practical/exhortatory observations in the cited commentary; if none is available, it says so instead of inventing generic filler.
- Commentary chapter responses are cached on the device after first access for later offline access.

COMMENTARY ATTRIBUTION
- Tyndale Open Study Notes: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Attribution is shown in the app footer and explanation view.
- John Gill, Matthew Henry, Jamieson–Fausset–Brown, and Adam Clarke entries are listed by the Free Use Bible API with Public Domain Mark licensing.
- API and documentation: https://bible.helloao.org/
- Scripture translation: World English Bible Updated (WEBU), public domain, sourced from eBible.org: https://ebible.org/engwebp/

INSTALL / UPDATE ON GITHUB PAGES
Upload the seven files in this folder to the root of the existing bible-verse-flip repository, replacing files with matching names, then commit changes. GitHub Pages will publish automatically.

The first explanation for a given chapter needs an internet connection. Successfully retrieved chapter commentaries are saved in browser storage for later offline access.

EXPLANATION LENGTH UPDATE — VERSION 21
- Shortened the full-Bible commentary display to match the original 12 curated explanations.
- Context, Meaning and Application remain concise mobile sections.
- Text is selected only in complete sentences.
- No sentence is cut mid-way, no word is clipped, and no artificial ellipses are added.
- The word targets are soft guides; a complete sentence is kept even when it runs slightly over a target.
- The original 12 expanded notes are preserved unchanged.
- This reduces the explanation to approximately the same mobile reading length as the original prototype, rather than the longer Version 19 output.


VERSION 21 FIX
Previous versions cut commentary at a word limit, sometimes leaving unfinished sentences. Version 21 selects complete sentences only. It favours coherent meaning over an exact word count.
