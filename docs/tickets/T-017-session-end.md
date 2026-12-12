# T-017 — Gentle session end

**Goal:** After the parent-chosen play time (default 10 min), the app winds down calmly: finishes the current round, a sleepy goodbye scene, soft music box tone, and returns to a locked "rest" screen until a parent restarts.
**Depends on:** T-014
**Decision D-5:** default session length (10 min unless Gilang changes it).

## Scope
1. `src/core/SessionClock` (injectable clock): counts only active play (paused in background and in Parent Area); emits `wind-down` at limit, never mid-answer: waits until the current round resolves, with a max 60 s grace.
2. `SessionEndScene`: Alina avatar waves goodbye with a recorded phrase (`goodbye` clip, placeholder flagged); animals "go to sleep" (`AnimalView.react('sleep')`); screen dims slowly; **no countdown, no text**.
3. Rest screen: a single large moon icon; tap → opens the parent gate; after passing, session resets. The child can't restart by tapping.
4. Setting "No limit" bypasses everything.
5. SaveStore keeps today's total play minutes (local only) for the parent's information in Parent Area.

## Out of scope
Notifications, cross-day limits, analytics.

## Acceptance criteria
1. Unit tests with a fake clock: limit reached mid-round → wind-down only after the round resolves; background time not counted; grace limit enforced; "no limit" never triggers.
2. e2e with accelerated clock: reaches SessionEndScene; chaos-monkey taps on the rest screen do not restart; correct gate answer does.
3. No visible countdown anywhere (screenshots + code search for countdown UI).
4. Screenshots (4 sizes) of the goodbye and rest screens.
5. Dimming has no flashing; luminance change ≤ 3 per second (computed in a test from the tween parameters).

## Prompt for Codex
```
Do ticket T-017 (docs/tickets/T-017-session-end.md) following AGENTS.md: injectable SessionClock counting only active play, wind-down after the current round, SessionEndScene and a parent-gated rest screen, no countdown or text visible to the child, tests with fake clocks, accelerated e2e, and screenshots.
```
