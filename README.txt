Flip A Verse – Swipe Navigation v36

Contents:
- index.html: application
- pastor-interpretations.json: attributed pastor interpretation records
- manifest.webmanifest and service-worker.js: installable PWA/offline support
- PNG icons

Deploy every file in this folder to the ROOT of the existing GitHub repository. Do not nest the files in another folder.

Verse selection:
- Only verse references with at least two DISTINCT pastor contributors are included.
- The included references are drawn from the first 50 references in the user-supplied index.
- If a user selects fewer pastors, only matching interpretations from those selected pastors are displayed.
- All indexed records for the selected verse and selected pastors are shown separately.

Swipe behaviour:
- Swipe left: show a new verse.
- Swipe up: show pastor interpretations for the current verse.
- Swipe down: return to the same verse.
- Swipe right: open the pastor selection menu.
- Lock selection prevents accidental changes to selected pastors.
- Gyroscope controls are disabled; screen gestures are used instead.

Editorial note:
- Each pastor entry is a concise attributed summary, not a verbatim quotation or combined theological interpretation.
- Source types are identified honestly; non-video sources are labelled. Timestamps are included only where verified.

Pastor additions in v35:
- Singapore: Wu Yuzhuang, Rev. Lek Aik Wee, Rev. Mark Chen, Joseph Prince.
- United Kingdom: Alun Johnson, Mike Kirkpatrick, Marty Monteith, Hedley Clemo.
- The pastor selector labels these eight contributors by ministry country; other contributors are not assigned an assumed country.


Version 36 changes:
- Copyright updated to © 2027 Roaring Productions.
- Added a Send Feedback email link addressed to admin@roaring.trade. Its prefilled email text identifies Roaring Productions and includes the 2027 copyright.
- Moved each interpretation's external source link(s) directly below its interpretation summary, before supporting Scripture, timestamp, source type and other source notes.
- Updated the service-worker cache name to v36.
