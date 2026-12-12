# T-007 — Rive-in-Phaser spike (go / no-go report)

**Goal:** Find out, with measurements, whether Rive characters can run smoothly inside our Phaser game on Android WebView, and how to integrate them. Output is a **report and a throwaway demo**, not a feature.
**Why (plain words):** Rive can make characters feel alive, but connecting it to our game engine is the part we can't predict. A one-day test now prevents building ten animals on a shaky base. [Guessing] it works; this ticket turns the guess into a fact.
**Depends on:** T-006
**Needs from Gilang:** one `.riv` file with a state machine (blink/idle/happy). Allowed sources: made by Gilang or a hired Rive designer, or a Rive Marketplace/community file whose licence allows commercial use (licence URL recorded). Without it, the spike is **blocked**, not faked.

## Scope
1. Read the official Rive web runtime docs (cite URLs) and choose an integration method; candidates: (a) Rive renders to an offscreen canvas used as a Phaser dynamic texture each frame; (b) DOM canvas overlay positioned over the game canvas. Implement the one you judge best, and (if time allows) the other, behind a `RiveAnimalView implements AnimalView` in `src/animation/rive/` (isolated; lint boundary: only this folder imports Rive).
2. Demo scene `?scene=rive` (dev-only, stripped from production like T-004) showing 1 then 3 then 6 Rive characters with state-machine inputs triggered on tap.
3. Measurements on: desktop Chromium (CI), and Android emulator **if** available at this point (T-011 not merged yet → say "not measured on Android" rather than guessing; the go/no-go becomes **provisional** until re-measured in T-012). Record: average and 95th-percentile frame time, JS heap, CPU use with 1/3/6 characters, bundle-size delta of the Rive runtime (WASM included), and APK-size delta estimate.
4. `docs/spikes/rive.md`: method chosen and why, numbers, problems found, workaround list, recommendation (**GO / GO-with-limits / NO-GO**), and what fallbacks cost.

## Out of scope
Adding Rive to the production scenes, authoring Rive art, changing the allow-list permanently (the dependency is added in a way that can be reverted; `check:policy` allow-list change only if the report says GO, in the same PR, called out).

## Acceptance criteria
1. Report exists with the 5 measurements for each of 1/3/6 characters, with the raw numbers file attached (`docs/spikes/rive-measurements.json`).
2. Demo runs with no console errors in CI e2e; 10 s video attached.
3. Report states clearly what was **not** measured (e.g. real Android devices) — no extrapolated numbers presented as measurements.
4. Rive runtime licence verified and quoted with URL.
5. Recommendation includes a decision table for Gilang: effort per animal (art layering + rigging hours estimate, labelled as estimate), runtime cost, risk.

## Prompt for Codex
```
Do ticket T-007 (docs/tickets/T-007-rive-spike.md) following AGENTS.md. This is a measured spike: integrate the Rive web runtime with Phaser behind RiveAnimalView, build a dev-only demo with 1/3/6 characters, measure frame time/heap/bundle size, and write docs/spikes/rive.md with a GO/GO-with-limits/NO-GO recommendation. If no .riv file is provided, stop and report blocked; do not fabricate assets or numbers.
```
