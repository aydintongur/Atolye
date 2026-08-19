# Atölye

A small offline-first job/task tracking PWA, built as a single-page vanilla JS app with Firebase for optional cloud sync. Turkish UI (`Atölye` — "workshop"; the app tracks jobs/businesses, their tasks, and calendar reminders).

*AI assistant feature is omitted from this public repository.*

## Features

- **Businesses/jobs** — track multiple jobs, each with its own task list, notes, and calendar events
- **Tasks** — todo/doing/done status, priority, due dates
- **Calendar** — per-job and general reminders/events
- **Offline-first** — usable fully locally without an account ("Giriş yapmadan devam et"); syncs to Firebase when signed in, with a local/cloud merge-conflict prompt if both have diverged
- **PWA** — installable, works offline via a service worker
- **AI assistant** — in the full version, a chat assistant (voice or text) can summarize notes and create/update/delete jobs, tasks, and events from natural-language requests. **Not included in this repository** — the assistant calls an external LLM API with a key that isn't meant to be public; the button is present in the UI but the underlying call is disabled here.

## Stack

Vanilla JavaScript, HTML, CSS (no build step) · Firebase (Realtime Database + Hosting) · Service worker for offline support

## Running it

It's a static site — no build step. Serve the directory with anything that serves static files, e.g.:

```bash
npx serve .
```

To enable cloud sync, fill in your own Firebase project config (see `index.html`) and `.firebaserc`, and deploy with the Firebase CLI:

```bash
firebase deploy
```

Firebase security is enforced via `database.rules.json` (per-user read/write only), not by hiding the client config — Firebase web API keys are meant to be public.

## Files

- `index.html` / `workspace.html` — the app (identical; two entry points)
- `manifest.json`, `icon.svg` — PWA manifest and icon
- `sw.js` — offline service worker
- `firebase.json`, `database.rules.json`, `.firebaserc` — Firebase hosting/database config
