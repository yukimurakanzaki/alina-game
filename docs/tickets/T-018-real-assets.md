# T-018 — Replace placeholders with real art, voice and sound effects (rolling, content-only PRs)

**Goal:** Turn the working-but-temporary assets into the real thing, one batch per PR (e.g. "Animals batch 1: cow, cat, duck").
**Why (plain words):** This is where the app gets its soul: Gilang's voice, the final art, real animal sounds. Code never changes in these PRs, so they are quick to review and low-risk.
**Depends on:** T-005 (and the content from Gilang)

## Who does what
- **Gilang:** art per `ART-STYLE-GUIDE.md`; records voice clips listed in `docs/recording-script.md` (T-002 generates it); chooses real sound effects.
- **Builder (Codex):** processes files: convert to m4a AAC, normalise loudness to −16 LUFS, trim silence, resize/compress art, update pack entries, set `placeholder:false`, fill `credits`, run validators.
- **Reviewer (Claude):** checks the numbers and consistency; Gilang approves look and sound.

## Recording guidance for Gilang (include in `docs/RECORDING-GUIDE.md`, written in this ticket)
Quiet room, phone 15 cm from mouth, a pop shield or sock over the mic, one clip per file, smile while recording, say a word at the same pace and pitch each time, leave 0.3 s silence before and after (the processor trims). Indonesian and English in separate sessions. Record the shared phrases too (where-is, great, hooray, goodbye, number words 0–20).
Sound effects: only CC0/own recordings or properly licensed; record the licence and source URL in `credits`.

## Scope per PR
1. Add raw files under `app/assets-src/<pack>/` (masters, not shipped) and processed files under `app/public/packs/<pack>/…` by a script `npm run process-assets -- <pack> <item>` (ffmpeg + sharp; deterministic, documented).
2. Update `pack.json` entries; `placeholder:false` only when **all** assets of that item are real.
3. Screenshots of the item in the app at 4 sizes; audio loudness report (numbers) per clip.

## Out of scope
Code changes beyond the asset processing script, new item types, schema changes.

## Acceptance criteria (per batch)
1. `validate:packs` passes; the number of remaining placeholders decreases by exactly the items in the batch; stated in PR.
2. Loudness report: each clip within ±2 LU of −16 LUFS, peak ≤ −1 dBFS.
3. Art passes the §5 checklist of the style guide, filled in by the reviewer in the PR comments; consistent with anchors when viewed in one 4-size screenshot set containing ≥ 6 items.
4. Every asset has `credits` and a licence from the allow-list; AI art logged in `docs/art/LOG.md`.
5. Release gate: `validate:packs --release` passes only when **all** items are real (tracked in the PR description as "x of y").

## Prompt for Codex
```
Do the asset batch described in docs/tickets/T-018-real-assets.md for pack <pack> items <list>. Use npm run process-assets (create it if missing, deterministic, ffmpeg+sharp), update pack.json credits and placeholder flags only for items whose art, name clips (both languages) and sound are all real. Do not change application code. Attach loudness numbers and 4-size screenshots.
```
