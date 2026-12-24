# Implementation plan

Nothing after phase 3 starts until the mockups are approved.

| Phase | Work | Done when |
|---|---|---|
| 1. Inspect | Repository assessment | `docs/architecture.md` (done) |
| 2. Research | QUITTR's public site and store listings | Summary below (done) |
| 3. Mockups | 17 screens, one wide layout, tokens, `DESIGN.md` | **Waiting for approval** |
| 4. Foundations | `tulia/` app, shared components, Vercel project linked to the repo | An empty app opens on its Vercel address |
| 5. Onboarding | Questions, goals, plan, PIN lock | Reaches Home with a saved plan |
| 6. Recovery | Home, tasks, check-ins, slips, stages, badges, patterns, backup | Streak rules tested for slips, missed days and date changes |
| 7. SOS and companion | Breathing, meditation, distractions, AI chat, urgent help | SOS works with no signal and no AI key |
| 8. Learn | Lessons, audio, challenges | All content opens offline, with sources listed |
| 9. Finish | Full test pass, accessibility, README, `docs/api-documentation.md` | Installs on the phone from the README steps |

The table assumes the phone-only design in `architecture.md`. If Django is chosen, phase 4 adds the server, database and sign in.

Each phase is one or more commits. No force pushes. Life OS files stay unchanged.

## What the QUITTR research showed

Based on public pages only. The app itself was not opened, so its inner screens were not studied first hand.

| QUITTR | TULIA |
|---|---|
| Quiz ending in a dependency score | Short quiz ending in a plan, with no score |
| Named orbs for streaks | Water that settles across nine stages |
| Large red panic button | Purple SOS on the main bar, breathing first |
| AI therapist character | Companion clearly labelled as an AI |
| Community feed | Left out. TULIA is for one person |
| Success-rate and health claims | None made |
| Content blocker | Not in the brief. A web app cannot block other apps or sites |

## Needed from the owner

1. Approval of, or changes to, the mockups
2. Phone only, or Django with a database
3. An AI provider key before phase 7, typed into Vercel by the owner
4. A check of the urgent-help numbers before they go in the app
