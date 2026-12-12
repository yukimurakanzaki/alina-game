# T-015 — Customization: cosmetics and tap actions

**Goal:** Parents (and Alina, with a parent) personalise: Alina's avatar outfit, the background theme, and what happens when an animal is tapped. Saved on the device.
**Depends on:** T-014
**Needs from Gilang:** art for ≥ 3 outfits, ≥ 3 backgrounds (style guide) — otherwise placeholders, flagged.

## Scope
1. Pack `kind: "cosmetic"` support in schema/validator/registry (slots `outfit`, `background`, `tap-reaction`); example pack `cosmetics` with 3 backgrounds, 3 outfits (placeholders allowed, flagged), 3 tap reactions (`jump`, `spin`, `say-name`) implemented as `AnimalView` reactions or scene behaviours defined in code and referenced by id.
2. `profile` in SaveStore: selected outfit/background/tap reaction; migration from earlier saves; unknown ids fall back to defaults.
3. Customization screen inside Parent Area (gated), showing big picture buttons (no text needed) with a live preview; the child can't reach it.
4. Selected background and tap reaction applied in Home and FindItemScene; outfit shown on the Alina avatar where it appears (Home) — if no avatar exists yet, create `AlinaAvatar` as a minimal layered sprite using the outfit art (placeholder art flagged).
5. Customization is never tied to performance or purchases; no "locked" items.

## Out of scope
Rewards/unlocks, stickers, remote cosmetic packs, new games.

## Acceptance criteria
1. Schema/validator negative tests for cosmetic packs (≥ 4).
2. e2e: select outfit/background/reaction in Parent Area → reload → Home shows the selection (screenshot comparison with thresholds committed, or DOM/hook assertion of the applied ids) and tapping an animal triggers the chosen reaction (hook assertion).
3. A save file with an unknown outfit id loads without error and uses the default (unit test).
4. 4-size screenshots of the customization screen and Home with 2 different configurations.

## Prompt for Codex
```
Do ticket T-015 (docs/tickets/T-015-customization.md) following AGENTS.md: cosmetic packs (outfit/background/tap-reaction), profile in SaveStore with safe fallbacks, a gated customization screen with a live preview, applied to Home and FindItemScene. No unlocks, no purchases, no text in child scenes.
```
