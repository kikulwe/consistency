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

## Scope decisions (24 December 2026)

- TULIA is for one person. Community, moderation, registration and nicknames are removed.
- Vercel is the host, replacing the "no Vercel" rule in the first brief.

## Conflicts and how to avoid them

| Conflict | Decision |
|---|---|
| Life OS uses the repo root and is live on GitHub Pages | Leave it untouched. TULIA goes in a new `tulia/` folder, and Vercel uses that folder as its root |
| Every push to `main` also redeploys Life OS | Harmless, because the Pages workflow copies only Life OS files |
| The repository is public | Secrets go in Vercel environment variables. No personal data or backups in git |

## Recommended design (waiting for approval)

One person on one phone does not need accounts or a shared database, so the recommendation is to drop Django:

```
index.html css/ js/ icons/ sw.js     Life OS, unchanged
tulia/
  src/        React, Vite, JavaScript, Tailwind, Framer Motion, Recharts
  api/        one small Vercel function for the AI companion
design/       mockups, screenshots, design system
docs/         this file, plan, API reference
```

| | Phone only (recommended) | Django and PostgreSQL |
|---|---|---|
| Where the record lives | On the phone, as in Life OS | On a hosted database |
| Sign in | PIN lock | Password for one account |
| Works with no signal | Yes, except AI chat | Only with extra work |
| Use on several devices | By moving a backup file | Yes |
| If the phone is lost | Restore the last exported backup | Data is still on the server |
| To run | Vercel | Vercel and a separate database service |

## Privacy and safety

- The AI key stays in the Vercel function and never reaches the browser
- The function needs a private passcode, because its address is public and anyone could otherwise use up the AI credit
- Chat text goes to the AI provider. Patterns are included only if the setting is on
- Messages suggesting danger show urgent help from fixed rules, not from the AI alone
- Notification text is discreet
