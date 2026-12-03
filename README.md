# Yogi — Meditation Tracker

Yogi is a nature-inspired meditation tracker that runs as a Progressive Web App.

## Features
- Preset or custom 1–180 minute meditation timer with selectable soft chime, singing bowl, gentle bells, or vibration where supported. Tapping an option previews it; Yogi also keeps the screen awake during a session when the device supports it.
- Daily streak, monthly calendar, minute totals, notes, session history, and export.
- A random meditation focus picker with 25 gentle words and phrases; it remembers the five most recent picks on this device and avoids them.
- Forest green and Golden Hour color schemes in a separate Appearance section.
- A tappable quote card that cycles through 100 short quotations with attributed authors and source works; the card shows one quote at a time.
- Offline app-shell caching after the first successful visit.

## Published app
Open [Yogi](https://ryanmcdonough89.github.io/Yogi/) in Safari on iPhone, then use Share → Add to Home Screen.

GitHub Pages publishes from the `main` branch root. Changes committed there trigger a new deployment.

## Data and timer notes
- Sessions, selected color scheme, selected ending cue, and recent focus picks are stored locally on this device and browser, not in a cloud account. Use Export to back up session history.
- Audio previews use soft synthesized tones. The chosen sound plays when the timer finishes while Yogi is active. iPhone may suspend a web app in the background, so keep Yogi open in Safari for the most reliable cue. Vibration-only appears only in browsers that support the vibration API; iPhone Safari does not support it.
- A screen wake lock can prevent automatic dimming while the timer is visible and running on supported devices. The operating system can release it due to visibility, power, or device settings; it cannot override a manual screen lock or guarantee an alert after leaving Yogi.
- If you used the earlier standalone HTML version, its localStorage data does not automatically transfer to the hosted app.
