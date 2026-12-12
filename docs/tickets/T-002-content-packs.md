# T-002 — Content-pack schema, loader, validator, Animals + Home packs

**Goal:** The content-pack format in `docs/CONTENT-PACKS.md` exists as code: schema, loader, registry, validator, and the two existing categories (Animals: cow, cat, dog, duck, chicken, goat; Home: cup, spoon, chair, lamp, clock, phone, bed, door) converted into packs.
**Why (plain words):** This is the "shape of a box" that every future animal, sound and voice goes into, with an inspector that refuses a box that is missing a language or a sound.
**Depends on:** T-001

## Scope
1. `src/content/schema.ts` (zod) = CONTENT-PACKS.md v1, `types.ts`, `PackSource` interface + `BundledPackSource`, `registry.ts` (list packs, get pack, get item, resolve asset URLs), clear typed errors.
2. `scripts/validate-packs.ts` + `npm run validate:packs` implementing all 10 rules in CONTENT-PACKS.md. Audio loudness/clipping checks use `ffmpeg` if available in CI; the script must fail loudly (not skip) if ffmpeg is missing in CI (`CI=true`), and may warn locally.
3. Packs `animals` and `home` under `app/public/packs/`. Names/legacy data come from `index.html` at repo root (`CATS`, `W`). Art: export the legacy SVG drawings to PNG (1x/2x) as **placeholders**; audio: generate short silent-free placeholder `.m4a` clips locally with ffmpeg (a soft tone is fine) — every such asset has `"placeholder": true`. Real animal-sound licences and Gilang's voice are T-018, not this ticket.
4. Home items keep `colorable` behaviour as pack data (`colorVariants`), because the legacy game has colour levels.
5. Unit tests: schema accepts the real packs; rejects ≥ 10 crafted bad packs (one per validator rule); registry returns typed items; missing file → clear error.
6. `validate:packs --release` fails on the placeholder assets (prove it in a test and show the failing output in the PR); normal mode passes.
7. Add `validate:packs` to CI.

## Out of scope
Playing audio, rendering anything, i18n service, game rules, replacing placeholders with real assets, remote loading.

## Acceptance criteria
1. `npm run validate:packs` passes; `npm run validate:packs -- --release` fails and lists every placeholder (count shown in PR).
2. ≥ 10 negative tests, each asserting the specific rule's error message; names of tests listed in PR.
3. Both languages have `nameAudio` for all 14 items; test enumerates them.
4. Removing any one referenced file in a temp copy makes validation fail (test).
5. Coverage for `src/content` ≥ 90% lines (config committed, not lowered).
6. Legacy names reproduced exactly (e.g. cow = Sapi/Cow; spoon says "Ting ting"/"Clink clink" appears as spoken-clip *text metadata* only if needed for recording scripts); a generated `docs/recording-script.md` lists every clip Gilang must record (id, language, text, filename) — produced by a script `npm run recording-script`.
7. `docs/CONTENT-PACKS.md` updated if the implemented schema differs; any difference listed in PR.

## Needs from Gilang
Nothing now (the recording script is for later).

## Prompt for Codex
```
Do ticket T-002 (docs/tickets/T-002-content-packs.md) following AGENTS.md. Implement the pack schema/loader/registry/validator exactly per docs/CONTENT-PACKS.md; convert the legacy Animals and Home data from index.html into packs with placeholder art/audio flagged placeholder:true; add validate:packs (with --release) and recording-script generation; add tests for all 10 validator rules. Do not play audio or render anything.
```
