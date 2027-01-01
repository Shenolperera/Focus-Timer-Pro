# Focus Timer Pro — Web App

Upgraded responsive web app based on the uploaded Focus Timer Pro source by Shenol Perera.

## Run locally
The application is dependency-free. In the `dist` folder, run `python -m http.server 8000` (or open `dist/index.html` using the VS Code Live Server extension). Then visit http://localhost:8000/. No npm, Firebase credentials, or APK required.

## Install
Use Chrome/Edge on PC or Android and the Install app/browser menu. On iOS use Safari > Share > Add to Home Screen. PWA install and offline caching require HTTPS or localhost and vary by browser. After an online load, the service worker caches the app shell. Alarm sound is a short original beep; background/locked-device alarms are not guaranteed. The actual countdown uses absolute timestamps and catches up when the app becomes active again.

## Features
- Start/pause, stop, reset, custom H/M/S duration and quick presets.
- 5/10/15/20/30-minute breaks, including automatic return to the remaining focus time.
- Optional alarm, keep-awake where supported, English/Russian, light/dark theme and personal name.
- Local session history, daily totals, efficiency, focus score, seven-day chart, CSV export.
- Private device-local storage. No analytics or external dependencies. The original Firebase config was an empty placeholder; this app uses local storage instead. It does not sync between devices or import a cloud history.

## Test
`node --test tests/engine.test.cjs` (from the project root). The deployed site serves `dist/`.

Keep the original archive independently. This is a separate upgraded project; no changes to the original website or repository are made.

## Version 4 additions
- Optional task title before starting a focus session; recorded in history and CSV. Finish/reset a session to change its title.
- Daily goal (1–1,440 minutes) and goal progress; streak counts consecutive calendar days with at least one completed focus session.
- Backup JSON export/import merges unique session records without overwriting previous history or the running timer. Keep backups private. History remains capped at 2,000 entries.
- Space starts/pauses when the page itself, not a form or button, is focused.
- Main timer layout remains minimal; analytics and backups are under View all; daily goal under Settings.
