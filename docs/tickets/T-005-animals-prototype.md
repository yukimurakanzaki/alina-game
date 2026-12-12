# T-005 — Animals screen visual prototype

**Goal:** One beautiful Animals screen: a calm background, three animal cards (cow, cat, duck) using the approved style-anchor art, each reacting when tapped (name spoken, soft bounce). This is the first thing Gilang judges for visual quality.
**Why (plain words):** Before building more, we check the *look and feel* on a real screen. If this isn't lovely, we fix the art pipeline now, when it's cheap.
**Depends on:** T-002, T-003, T-004
**Needs from Gilang:** the three approved style-anchor images (cow, cat, duck) per `docs/ART-STYLE-GUIDE.md` §3, as master PNGs in `docs/art/anchors/`, plus `docs/art/LOG.md` entries. **If they are not delivered, the builder must not invent art:** use the placeholder pack and report the ticket as "prototype with placeholder art — visual quality not assessable".

## Scope
1. `src/scenes/AnimalsPrototypeScene.ts` reachable from Boot (and `?scene=animals`). Layout from T-004: 3 cards (portrait: stacked/staggered; landscape: row). Background: a soft image or procedural gradient from the style guide palette, nothing tappable-looking.
2. Card tap: animal does a squash-and-bounce (simple tween — the `AnimalView` abstraction arrives in T-006; implement the tween inside the scene as a clearly marked `TODO(T-006)` to be moved), plays `sfx` then `nameAudio` in the current language via AudioService, and the card gently glows. Taps during playback are accepted without queue pile-up (latest wins).
3. Language toggle: a flag icon button (top corner, ≥ 96 dp) switching `id`/`en`; the next tap uses the new language's clip.
4. Art loaded through the content registry (no hard-coded file paths); 2x assets chosen by device pixel ratio.
5. Texture memory sanity: the scene logs (dev) total texture bytes; PR reports it.
6. Replace the BootScene circle as the app's first screen (circle stays in dev flag).

## Out of scope
Any game logic, levels, stars, parent area, Rive, background music, final voice/sfx (placeholders OK and flagged), other categories.

## Acceptance criteria
1. 4 sizes × 2 states (idle, mid-bounce) = 8 screenshots; nothing cropped, cards ≥ 96 dp, art sharp (2x used on a DPR=2 run, shown by a test asserting the `@2x` key loaded).
2. e2e: tap each card → spy shows `sfx` then `nameAudio` clip keys in order for `id`; toggle language → `en` keys; rapid 5 taps within 1 s end with exactly one sequence playing (assert via fake backend).
3. No console warnings; no network requests after load (Playwright request log asserted empty besides the app files).
4. `validate:packs` passes; art used is the anchor art (hash of file in pack equals the file in `docs/art/anchors`) **or** the PR clearly states placeholder art was used.
5. A 10-second screen recording (Playwright video) of tapping each animal is attached.

## Prompt for Codex
```
Do ticket T-005 (docs/tickets/T-005-animals-prototype.md) following AGENTS.md. Build AnimalsPrototypeScene using the content registry, AudioService, layout system and the approved anchor art if present in docs/art/anchors (otherwise placeholder art, clearly reported). Provide screenshots at 4 sizes x idle/mid-bounce, e2e proving audio order, and a short Playwright video. Do not invent art or add game logic.
```
