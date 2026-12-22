# MeDasboard

A personal life organizer for iPhone and iPad: daily plan, to-do list, habits, water, sleep, movement and reading trackers, a week planner with drag and drop, a weekly review with charts, a year view, goal maps and notes.

It runs as a web app. Open the site in Safari, tap Share, then **Add to Home Screen**. It works offline.

## Sync

Without settings, everything stays on the device. To sync between devices, create a free Firebase project, turn on Google and Email/Password sign-in and Cloud Firestore, paste the web app settings into `firebase-config.js`, and publish the rules in `firestore.rules`.

## Files

- `index.html` the whole app
- `sw.js` offline support
- `firebase-config.js` sync settings
- `firestore.rules` database rules: each person reads and writes only their own data
- `fonts/` Instrument Sans, Sofia Sans Extra Condensed, DM Mono and Barlow Condensed, under the SIL Open Font License
- `vendor/xlsx.full.min.js` SheetJS Community Edition, Apache 2.0, for spreadsheet export
