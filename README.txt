Flip A Verse – Pastor Insights v26

Contents:
- index.html: application
- pastor-interpretations.json: verse-centric pastor records; multiple entries are stored and displayed when available
- manifest.webmanifest and service-worker.js: installable PWA/offline support
- PNG icons

Deploy every file in this folder to the ROOT of the existing GitHub repository. Do not put them in a nested folder.

App behaviour:
- Tilt right: next verse from the 50-verse index.
- Tilt left: every interpretation record for the current verse from selected pastors (not just the first match).
- Pastor menu: multi-select; all pastors are selected by default on this update. The verse picker only chooses verses with at least one interpretation from the selected pastor(s).
- Tilt sensor: starts after content loads; recalibrates after the pastor menu closes, screen rotation and app resume. It uses stable calibration and a median filter while retaining the 22-degree deliberate tilt threshold.

Editorial note:
- Each pastor entry is shown separately. Summaries are short paraphrases of the indexed sermon excerpts, not direct quotations or a combined theological interpretation.
- Source pages and timestamps are listed where verified. Some source indexes note that transcript text is machine-generated; consult the recording for exact wording.
- No missing interpretation is invented. Multiple entries are included for verses where additional sermon records were identified.
