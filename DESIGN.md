# TULIA design

**Status:** mockups ready for approval. No application code has been written.

- Screens: `design/mockups/` (open `01-splash.html` in a browser; the main links between screens work)
- Pictures: `design/screenshots/`
- Tokens and fonts: `design/design-system/` (`tokens.css`, `tokens.json`, `components.md`)

People, posts and figures in the mockups are made-up sample data.

## The idea

*Tulia* is Swahili for settle down. The one signature graphic is a circle of water: rough at the start, still at the end. It is the logo, the progress orb, the milestone art, the breathing guide and the avatar. Wave height carries meaning: the more settled days, the flatter the lines. Everything around it stays plain.

Three rules follow from the subject:

1. **Green is yours, purple is support.** Green marks progress and main actions. Purple marks SOS, breathing and the companion. SOS is never red, because an alarm colour adds stress.
2. **A slip does not erase anything.** The current run restarts. Total calm days, badges and history stay.
3. **No unproven claims.** No success rates, "brain rewiring" or medical promises. Lessons list their sources and reviewer.

## Colour

| Token | Hex | Use |
|---|---|---|
| background | `#08090D` | Every screen |
| card | `#151720` | Cards, inputs, navigation |
| raised | `#1D202C` | Secondary buttons, icon tiles |
| line | `#262A37` | Tracks, unselected outlines |
| primary | `#36C98F` | Main buttons, progress. Text on it is `#04140D` |
| secondary | `#9166FF` | SOS and support buttons. Text on it is `#0A0418` |
| secondary-text | `#B7A0FF` | Purple text. `#9166FF` is too dark for small text on cards |
| text / text-2 / text-3 | `#F2F4F8` / `#B4B9C8` / `#969CAE` | Main / supporting / detail |

## Type

Familjen Grotesk for headings and large numbers, Figtree for everything else. Both are open licensed and stored in the repo.

| Role | Size | Weight |
|---|---|---|
| Streak number | 76 | 700 |
| Page title | 30 (up to 38 on Welcome and SOS, 24 to 26 beside a back button) | 700 |
| Section title | 19 | 600 |
| Reading text | 17, line height 1.65 | 400 |
| Body | 15 to 16, line height 1.5 | 400 to 600 |
| Detail | 13 to 14 | 400 |
| Navigation label | 12 | 600 |

## Space and shape

20 px screen edge, 22 px between groups, 10 to 16 px inside groups, 18 px card padding. Cards 22 px radius, buttons 18 px, icon buttons 14 px. Buttons are 54 px tall and no touch target is under 44 px.

## Motion

- Water drifts sideways on a slow loop. The breathing circle grows and shrinks on the 4, 4, 6 count.
- Progress ring fills once when Home opens (900 ms). Screens change in 240 ms.
- Reduce motion, from the phone or from Settings, stops all of it and keeps the finished picture.

## Responsive behaviour

| Width | Layout |
|---|---|
| Under 600 | One column, bottom bar with SOS in the centre |
| 600 to 1023 | One centred column, at most 480 px wide, same bottom bar |
| 1024 and up | Side menu replaces the bottom bar, SOS stays pinned in it. Home, Patterns, Learn and Community use two columns. See mockup 20 |

Onboarding, SOS, Breathing and Article stay a single centred column at every width. Text can grow to 200% without clipping because no card has a fixed height.

## Screens

| # | Screen | Layout | Main interactions |
|---|---|---|---|
| 1 | Splash | Mark, name, tagline | Moves on by itself: Welcome if new, Home if signed in |
| 2 | Welcome | Mark, promise, three facts, two buttons | Get started, sign in |
| 3 | Questionnaire | Step bar, one choice list, trigger chips | Any question can be skipped |
| 4 | Goals | Selectable cards, own-words box | Up to three goals. The text returns on SOS |
| 5 | Plan | Daily, urge and stage cards | Adjust or start |
| 6 | Home | Orb, week, today list, latest stage | Tick tasks, tap orb for Journey |
| 7 | Journey | Totals, nine stages | Check in, log a slip |
| 8 | Milestone | Stage art, level bar, badges | Opens when a stage is reached |
| 9 | Patterns | Weekly urges, runs, triggers, one suggestion | Week, month, all time. Accept the suggestion |
| 10 | SOS | Breathe first, three alternatives, own reason | "It passed" or "I slipped" logs the urge |
| 11 | Breathing | Guide circle, five rounds | Pause, stop early |
| 12 | Companion | Chat, action card, quick replies | Labelled as an AI. Risk messages lead to urgent help |
| 13 | Learn | Feature, lessons, audio, challenges | Filter chips scroll sideways |
| 14 | Article | Cover, text, practice, mark as read | Save, listen |
| 15 | Community | Filter chips, posts | Write, support, report |
| 16 | Post | Post, replies, reply box | Reply, report, support |
| 17 | Challenges | Active, available, finished | Join, daily tick |
| 18 | Profile | Nickname, totals, reason, goals | Links to plan, badges, patterns |
| 19 | Settings | Privacy, reminders, accessibility, account | Lock, download data, delete account |
| 20 | Home, wide | Side menu and two columns | Same as Home |

Still to be drawn in the same components: sign in, register, password reset, check-in form, slip form, write a post, moderation queue.
