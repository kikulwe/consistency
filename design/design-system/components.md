# Components

Shared parts seen in the mockups. Each becomes one React component.

| Component | Used for | States |
|---|---|---|
| Water | Logo, orb, stages, avatar, covers | `calm` 0 to 1, still or drifting, not yet reached (grey) |
| ProgressOrb | Water plus ring and day count | Loading, day 0, in progress |
| Button | Primary green, support purple, quiet grey | Focus, pressed, busy, disabled |
| IconButton | Back, close, settings | Always has a spoken label |
| Card | Groups that belong together | Plain, tappable |
| ChoiceRow, GoalCard, Chip | Onboarding and filters | Selected uses outline, fill and tick or dot, not colour alone |
| TaskRow | Today list | Open, done |
| WeekStrip | Home | Kept, today, ahead, slip |
| StageRow | Journey | Reached, current, ahead |
| Badge | Milestones | Earned, in progress with count |
| BarChart, TriggerBar | Patterns | Empty state asks for a first check-in |
| MessageBubble, ActionCard | Companion | Sending, failed with retry |
| PostCard, Reply | Community | Pending review, hidden, reported |
| SettingRow, Switch | Settings | On, off |
| BottomBar, SideMenu | Navigation | Current page marked in colour and for screen readers |

## Stages

Ripple 1, Drift 3, Ease 7, Settle 14, Steady 30, Clear 60, Deep 90, Still 180, Tulia 365.
