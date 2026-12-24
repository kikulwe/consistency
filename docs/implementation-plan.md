# Implementation plan

Nothing after phase 3 starts until the mockups are approved.

| Phase | Work | Done when |
|---|---|---|
| 1. Inspect | Repository assessment | `docs/architecture.md` (done) |
| 2. Research | QUITTR's public site and store listings | Summary below (done) |
| 3. Mockups | 19 screens, one wide layout, tokens, `DESIGN.md` | **Waiting for approval** |
| 4. Foundations | `frontend/` and `backend/` set up, components from `components.md`, checks on GitHub Actions | Components match the mockups at 390 and 1280 px |
| 5. Accounts and onboarding | Register, sign in, password reset, questionnaire, goals, plan | A new user reaches Home with a saved plan |
| 6. Recovery | Home, tasks, check-ins, slips, stages, badges, patterns | Streak rules tested across time zones, slips and missed days |
| 7. SOS and companion | Breathing, meditation, distractions, AI chat, urgent help | SOS works with no AI key and with no signal |
| 8. Learn and community | Lessons, audio, challenges, posts, replies, moderation | A post cannot appear without review |
| 9. Finish | Full test pass, accessibility, README, `docs/api-documentation.md` | All tests pass and a clean install works from the README |

Each phase is one or more commits. No force pushes. Life OS files stay unchanged.

## What the QUITTR research showed

Based on public pages only. The app itself was not opened, so its inner screens were not studied first hand.

| QUITTR | TULIA |
|---|---|
| Quiz ending in a dependency score | Short quiz ending in a plan, with no score |
| Named orbs for streaks | Water that settles across nine stages |
| Large red panic button | Purple SOS on the main bar, breathing first |
| AI therapist character | Companion clearly labelled as an AI |
| Community feed | Nicknames, reviewed posts, supportive replies |
| Success-rate and health claims | None made |
| Content blocker | Not in the brief. A web app cannot block other apps or sites |

## Needed from the owner

1. Approval of, or changes to, the mockups
2. Hosting choice (see `architecture.md`)
3. An AI provider and key before phase 7, set as an environment variable
4. A named person to review lesson content, and someone to moderate posts
5. Verified urgent-help numbers for each country at launch
