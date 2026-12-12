# T-008 — Find-the-item rules (pure logic)

**Goal:** The game's brain as plain tested code: which items to show, what counts as a correct tap, how stars and levels progress. No pictures, no sound.
**Why (plain words):** The rules are the part that must never be wrong (e.g. showing two identical animals, or punishing a mistake). Testing them separately makes that provable.
**Depends on:** T-002

## Scope
1. `src/games/find-item/rules/`: `createSession(pack, progress, rng)`, `nextRound()`, `answer(itemId)`, `progressAfter()`; types for `Round {targetId, choices[], promptType: 'name'|'sound'|'color'}` and `AnswerResult {correct, feedback: 'celebrate'|'gentle-retry'|'hint', starsDelta, levelUp}`.
2. Behaviour ported from the legacy game (`index.html` functions `nextRound`, `pick`, `ask`) **and** corrected to the design rules: no fail state; wrong tap → `gentle-retry` (names what was tapped, re-asks the target; never decreases stars); after 2 wrong taps on one round, a `hint` (target wobbles); 5 stars → next level; last level loops to a "mastery" mode that mixes earlier levels.
3. Levels come from the pack's `levels`; `color` rounds only from items with `colorVariants`; choices never contain duplicates or items the child saw as target in the last 2 rounds (when enough items exist); with N items, `choices ≤ N`.
4. Deterministic seeded RNG injected (`mulberry32` or similar) — no `Math.random` in the module (lint rule).
5. 100% line and branch coverage on `rules/`; property-style tests: for 1000 seeds × every level, the target is always among the choices exactly once, choices are unique, and no round repeats the immediate previous target.

## Out of scope
Phaser, audio, rendering, storage calls (progress passed in/out as plain data), parent settings.

## Acceptance criteria
1. Coverage report shows 100% line + branch for `src/games/find-item/rules` (threshold committed).
2. The property tests above exist, run ≥ 1000 seeds, and pass.
3. A test demonstrates "no failure": any sequence of wrong answers never reduces stars, never ends the session, and always eventually yields a `hint`.
4. Lint proves `rules/` imports nothing from Phaser/DOM/audio/storage (negative fixture).
5. A short `docs/games/find-item.md` explains rules in plain words (for Gilang) with a table of level → prompt type → number of choices.

## Prompt for Codex
```
Do ticket T-008 (docs/tickets/T-008-find-item-rules.md) following AGENTS.md. Implement the pure find-item rules with seeded RNG, no failure states, hints after 2 wrong taps, level-up at 5 stars, 100% line+branch coverage and property tests over 1000 seeds. Port intent from index.html's legacy logic, but follow the child-safety rules in AGENTS.md. No Phaser/audio/storage imports.
```
