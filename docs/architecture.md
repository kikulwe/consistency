# Architecture assessment

Inspected 24 December 2026 at commit `3abacc6`.

## What is here now

`consistency` holds **Life OS** 6.0, a live phone app at https://kikulwe.github.io/consistency/.

| Area | Finding |
|---|---|
| Frontend | Plain HTML, CSS and ES modules. No framework, build step or dependencies |
| Backend | None |
| Database | IndexedDB on the phone (`life-os`: `docs`, `photos`). No server data |
| Accounts | None. Optional Face ID or PIN lock on the device |
| Hosting | GitHub Pages, redeployed on every push to `main` |
| Offline | Service worker caches a fixed file list |
| Modules | Budget, Tasks, Gym, Style, Consistency |
| Tests | None |
| Branches | `main`, and the already merged `life-os` |
| Visibility | Public |

## What TULIA can reuse

The code is not React, so ideas and logic carry over rather than files.

- Streak, best run and completion-rate logic in `js/modules/consistency.js`
- Date helpers in `js/core/util.js`
- Lock design in `js/core/lock.js`
- Backup and erase flow in `js/settings.js`

## Conflicts and how to avoid them

| Conflict | Decision |
|---|---|
| Life OS uses the repo root and is live | Leave it untouched. TULIA goes in new `frontend/` and `backend/` folders |
| The brief says to use the existing database, but it only exists on one phone | It cannot hold accounts or a community. Use Django models: SQLite in development, PostgreSQL when hosted |
| GitHub Pages serves files only and cannot run Django | Accounts, community and AI need a server. See "Hosting" |
| The Life OS service worker controls everything under `/consistency/` | If TULIA is ever served from the same Pages site, change that worker first or it will answer with Life OS |
| Tailwind resets could affect Life OS | Separate build, separate HTML page, nothing shared |
| The repository is public | Secrets stay in environment variables. No real user data, database files or exports in git |

## Proposed structure

```
index.html css/ js/ icons/ sw.js     Life OS, unchanged
frontend/   React, Vite, JavaScript, Tailwind, Framer Motion, Recharts
backend/    Django, Django REST Framework
  accounts/ recovery/ analytics/ companion/ learning/ community/
design/     mockups, screenshots, design system
docs/       this file, plan, API reference
```

## Privacy and safety

This is sensitive data, so these are requirements:

- Nickname shown everywhere, email never shown to other people
- Data download and full account deletion
- AI calls go through the backend, so the key never reaches the browser. The user chooses whether the companion sees patterns
- Messages suggesting danger get urgent-help information from fixed rules, not from the AI alone
- Adults only. Posts are reviewed before they appear, and can be reported
- Discreet notification text

## Hosting: open decision

The brief rules out Vercel and other hosts. The owner asked on 24 December 2026 whether Vercel could be used after all.

| Option | Result |
|---|---|
| GitHub only | Source is on GitHub, the full app runs on a computer |
| Vercel plus PostgreSQL | React and Django both hosted. The database is a separate service |

The code will read its settings from environment variables, so either option works without a rewrite.
