# Yogi — Meditation Tracker

Yogi is a nature-inspired meditation tracker that runs as a Progressive Web App.

## Features
- Preset or custom 1–180 minute meditation timer with a gentle completion chime and vibration where supported.
- Daily streak, monthly calendar, minute totals, notes, session history, and export.
- Forest green and Golden Hour color schemes.
- A tappable quote card that cycles through 16 concise quotations with their authors and source works.
- Offline app-shell caching after the first successful visit.

## Published app
Open [Yogi](https://ryanmcdonough89.github.io/Yogi/) in Safari on iPhone, then use Share → Add to Home Screen.

GitHub Pages publishes from the `main` branch root. Changes committed there trigger a new deployment.

## Data and timer notes
- Sessions and the selected color scheme are stored locally on this device and browser, not in a cloud account. Use Export to back up session history.
- The gentle three-note chime plays when the timer finishes while Yogi is active. iPhone may suspend a web app in the background, so keep Yogi open in Safari for the most reliable cue. Vibration depends on device and browser support.
- If you used the earlier standalone HTML version, its localStorage data does not automatically transfer to the hosted app.
