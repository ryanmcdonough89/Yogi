# Yogi — Meditation Tracker

Yogi is a nature-inspired meditation tracker that runs as a Progressive Web App.

## Features
- Adjustable meditation timer with a gentle completion chime and vibration where supported.
- Daily streak, monthly calendar, minute totals, notes, session history, and export.
- Forest green, Golden Hour, and Visionary Multicolor color schemes.
- Offline app-shell caching after the first successful visit.

## Published app
Open [Yogi](https://ryanmcdonough89.github.io/Yogi/) in Safari on iPhone, then use Share → Add to Home Screen.

GitHub Pages publishes from the `main` branch root. Changes committed there trigger a new deployment.

## Data and timer notes
- Sessions and the selected color scheme are stored locally on this device and browser, not in a cloud account. Use Export to back up session history.
- Timer progress catches up when the app returns to the foreground. iPhone may suspend a web app in the background, so keep Yogi open for the most reliable completion sound.
- If you used the earlier standalone HTML version, its localStorage data does not automatically transfer to the hosted app.
