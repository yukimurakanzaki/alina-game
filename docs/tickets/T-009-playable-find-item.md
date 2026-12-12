# T-009 — Home, category menu and a playable Find-the-item scene

**Goal:** A complete playable loop in the new app: home screen → pick Animals or Home → play find-the-item with levels, stars, spoken prompts and feedback → back.
**Why (plain words):** This is the old game rebuilt on the new shelf. When it feels as good as the old one (plus better visuals), the foundation is proven.
**Depends on:** T-005, T-008

## Scope
1. `HomeScene`: two big category cards from packs (cover art) + language flag button + (corner) unlabeled parent-gate hook that does nothing yet (`TODO(T-014)`, hit area exists, opens nothing; PR must say so).
2. `FindItemScene`: renders a round from the rules, spoken prompt via composed clips (shared "where is" phrase + item name), choices as cards with `AnimalView` (animals) or static art (home items), result feedback per `AnswerResult` (celebrate = sparkles + animal happy + "Hooray" clip; gentle-retry = soft wobble + names the tapped item + re-asks; hint = target wobbles), star row (icons only), level-up celebration, return-home button (icon, ≥ 96 dp).
3. Colour levels for Home items using `colorVariants`.
4. Progress persisted via SaveStore (level, stars per category), restored on launch.
5. Scene transitions: fade ≤ 300 ms, no flashing; audio from previous scene never bleeds into the next.
6. No text anywhere in child UI.

## Out of scope
Parent gate logic, customization, session timer, road puzzle, real assets (placeholders flagged), Android packaging.

## Acceptance criteria
1. e2e plays through 3 full levels using the seeded RNG and test hook (always-correct answers), asserting level and star values in SaveStore and the order of audio clip keys for a sample round in both languages.
2. e2e "chaos monkey": 200 random taps at random positions over 30 s (seeded) produces no console error, no stuck state (a new round is eventually shown), no more than one voice sequence active at any time (assert max concurrency = 1).
3. e2e: wrong tap three times in a round → hint shown; stars never decrease (asserted).
4. Reload mid-level restores level/stars (e2e).
5. Screenshots: home, round with 2/3/4 choices, level-up, colour level — 4 sizes each, attached.
6. Lint/tests/policy/validate all pass; no `Math.random` outside the injected RNG (lint).
7. The PR lists exactly which assets are placeholders.

## Prompt for Codex
```
Do ticket T-009 (docs/tickets/T-009-playable-find-item.md) following AGENTS.md: HomeScene, FindItemScene wired to the pure rules (T-008), content registry, AudioService, AnimalView and SaveStore. Include the e2e playthrough, chaos-monkey test, hint/no-decrease test, reload persistence test, and screenshots at 4 sizes. The parent-gate corner is an inert hit area marked TODO(T-014) and must be reported as not implemented.
```
