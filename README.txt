Flip A Verse – Pastor Insights v28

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

Tilt behaviour:
- Tilt right: next eligible verse.
- Tilt left: all interpretations from selected pastors for the current verse.
- After scrolling the interpretation panel, sensor actions pause briefly and recalibrate automatically from the phone's resting position.
- On iPhone, motion permission still requires a user gesture.

Editorial note:
- Each pastor entry is a concise attributed summary, not a verbatim quotation or combined theological interpretation.
- Source types are identified honestly; non-video sources are labelled. Timestamps are included only where verified.
