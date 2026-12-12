# T-014 — Parent gate and parent area

**Goal:** A hidden-from-the-child area, protected by a gate a toddler (and a bored older sibling) can't pass by tapping, with the first settings: default language, volume, session length (stored only; enforced in T-017).
**Depends on:** T-009
**Policy:** Google Play Families requires a gate before anything that leaves the app, purchases, or settings meant for adults; we also use it to protect settings.

## Scope
1. `src/parent/ParentGate`: invoked from the corner target on Home (T-009) and from the Android back button on Home (T-012 hook). Step 1: press-and-hold 2 s with a visible, calm progress ring (the child sees no text). Step 2: a **randomized** two-step question, spoken in the current language from number-word clips and shown as numerals, answered on an on-screen keypad. Wrong answer → new question; 3 wrong → cool-down of 30 s with a calm message; never reveals the correct answer; question generated from a seeded RNG injected for tests. (Number-word clips 0–20 per language are added to the shared phrase manifest; placeholder-flagged until recorded.)
2. `ParentArea` scene: language default (flag buttons), music/effects volume sliders, session length picker (5/10/15/20/no limit), "About" (version, credits for art/sfx from pack `credits`, AI-generated art disclosure), "Reset progress" (double-confirm). Parent UI may contain **text** (id/en string tables in `src/i18n/parent.{id,en}.json`), since it's for adults; type ≥ 18 sp.
3. All settings stored via SaveStore; exit from Parent Area returns to Home.
4. Accessibility: gate works with TalkBack off by default; document the decision.

## Out of scope
Customization UI (T-015), enforcing session length (T-017), purchases, external links (none allowed), any account.

## Acceptance criteria
1. Unit tests: question generator never produces the same question twice in a row, answers always integer in range 2–40, 1000 seeds; wrong-answer cool-down logic with fake timers.
2. e2e: a rapid-tapping chaos monkey (200 taps, 30 s, seeded) on Home never opens the Parent Area (assert), while the scripted correct sequence does.
3. e2e: language/volume/session settings persist across reload and affect the next scene's first clip language/volume (spy).
4. "Reset progress" requires two confirmations; after it, SaveStore equals defaults (test).
5. Screenshots (4 sizes) of gate step 1, step 2, Parent Area.
6. No external link or network request exists in the Parent Area (check:policy + e2e request log).
7. Both language tables are complete (test compares key sets).

## Prompt for Codex
```
Do ticket T-014 (docs/tickets/T-014-parent-gate.md) following AGENTS.md: hold-then-randomized-math ParentGate, ParentArea with language/volume/session-length/about/reset, settings persisted in SaveStore, id+en string tables, chaos-monkey e2e proving a toddler cannot open it, and screenshots. No external links.
```
