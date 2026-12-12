# T-004 — Responsive layout system + screenshot harness

**Goal:** One way to lay things out so every screen works on phones and tablets, in portrait and landscape, and a repeatable way to take proof screenshots.
**Why (plain words):** Alina plays on a phone today; tablets and other phones come with Play Store. If we don't fix layout rules now, each screen will be re-fixed later. The screenshot tool is how Claude verifies "looks good" instead of trusting words.
**Depends on:** T-001

## Scope
1. `src/ui/layout.ts`: pure functions mapping canvas size → layout tokens (columns, card size, margins, minimum tap size in px derived from dp using devicePixelRatio and a 160-dpi base), orientation, safe-area insets (CSS `env(safe-area-inset-*)` read through `platform`-free DOM helper allowed in `ui/`). Phaser scale mode: `FIT`/`RESIZE` decision documented in `docs/decisions/0002-scaling.md` with a test matrix.
2. `src/ui/theme.ts`: tokens (palette from ART-STYLE-GUIDE, radii, spacing).
3. `src/ui/Card.ts` and `src/ui/Button.ts` (icon-only, 3 states, ≥ 96 dp hit area even if the visual is smaller; hit areas never overlap by < 16 dp).
4. A dev-only `LayoutDemoScene` (reachable with `?scene=layout`, excluded from production build by a build flag; proof: `dist` contains no reference to it) showing 2/3/4/6 cards in each orientation.
5. `npm run e2e` produces a **screenshot set** for named scenes at 4 sizes into `app/e2e-output/<scene>/<size>.png`, and a JSON report of measured hit-area sizes. Test fails if any interactive element is under 96 dp or overlaps another hit area or is outside the safe area.
6. Unit tests for layout functions on a table of ≥ 12 sizes including 360×640, 390×844, 412×915, 600×960, 800×1280, 1280×800, 1920×1200 and foldable-like 700×840.

## Out of scope
Real art, any game scene, platform/Capacitor, animation.

## Acceptance criteria
1. Layout tests pass for the size table; no card is smaller than 96 dp at any size and cards never cut off.
2. e2e hit-area test fails when a button is deliberately shrunk (prove with a committed negative test).
3. 4 screenshots × 4 card counts = 16 images attached; Claude can see consistent margins and nothing cropped.
4. `dist` contains no LayoutDemoScene code (grep proof in PR).
5. `docs/decisions/0002-scaling.md` committed.

## Needs from Gilang
Nothing.

## Prompt for Codex
```
Do ticket T-004 (docs/tickets/T-004-layout-screenshots.md) following AGENTS.md: layout tokens, Card/Button with >=96dp hit areas, a dev-only LayoutDemoScene stripped from production, a Playwright screenshot+hit-area report at 4 sizes, and the scaling decision doc. Negative tests required.
```
