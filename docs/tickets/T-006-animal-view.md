# T-006 — AnimalView interface and tween animations

**Goal:** Animals are drawn and animated through one interface (`AnimalView`), implemented with tweens now, so Rive (or anything else) can replace it later without touching scenes.
**Why (plain words):** A power socket standard. Today we plug in a simple animator; later a fancier one, no rewiring.
**Depends on:** T-005

## Scope
1. `src/animation/AnimalView.ts`: `idle()`, `react('happy'|'wobble'|'sleep')`, `lookAt(x,y)`, `setReducedMotion(boolean)`, `destroy()`; typed `AnimationProfile` (`small-animal`, `large-animal`, `bird`, `object`) from the pack's `animation.profile`.
2. `TweenAnimalView`: idle = slow breathing (scale ±2%, 3–4 s loop); happy = squash-stretch jump with shadow scaling; wobble = gentle rotate; sleep = slow scale down + dim. Easing and durations defined as data per profile (`profiles.ts`). Only one attention motion at a time (new reaction cancels previous cleanly, returns to idle).
3. Move the T-005 inline tween into `TweenAnimalView`; remove the `TODO(T-006)`.
4. Reduced-motion: honour `prefers-reduced-motion` (and a SaveStore flag later): reactions become a gentle fade/scale of ≤ 4%.
5. Unit tests with a fake scene/tween manager for state transitions (idle → happy → idle; cancel; destroy has no leaks); e2e frame-sampling test: during `happy`, sprite y-position changes over time and returns to the baseline within 1 px after the animation (sampled by Playwright via the test hook).

## Out of scope
Rive, new art, sound, game rules.

## Acceptance criteria
1. Scenes import only `AnimalView` (lint rule proves no scene imports `TweenAnimalView` directly except the factory).
2. State-machine tests (≥ 8 cases) pass; destroy leaves 0 active tweens (assert).
3. e2e frame-sampling test passes; chart or table of sampled y-values in the PR.
4. 10 s video of idle + each reaction at phone portrait and tablet landscape.
5. No jitter: the e2e test asserts the final resting transform equals the initial one within 1 px and scale within 0.5%.

## Prompt for Codex
```
Do ticket T-006 (docs/tickets/T-006-animal-view.md) following AGENTS.md: define AnimalView, implement TweenAnimalView with data-driven profiles, move the prototype tween into it, honour reduced motion, add state-machine unit tests and an e2e frame-sampling test. No Rive.
```
