# Attendance Tracker

Mobile-first attendance tracker for two classes (IPE & ME). Single static site — no server, no build step. All data lives in your browser's `localStorage`.

## Host on GitHub Pages

1. Push this folder to a GitHub repo.
2. Settings → Pages → Source: `main` branch, root `/`.
3. Open the published URL on your phone. Optionally "Add to Home Screen" for an app-like feel.

## Files

- `index.html` — app shell, styling
- `data.js` — pre-loaded rosters (IPE 27 students, ME 25 students)
- `app.js` — views & state

## Features

- **Today** — pick a date and C1/C2 slot, tap P or A for each student. "Mark all present" speeds things up.
- **Roster** — search, per-student attendance %, tap a student to see their full history.
- **Sessions** — every saved session grouped by date.
- **More** — add students, export CSV, full JSON backup/restore, reset.

Edits to a previous session just overwrite the saved one — re-open it from the Sessions tab.
