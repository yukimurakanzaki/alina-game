# T-003 — Services: i18n, SaveStore, AudioService

**Goal:** Three small, tested services every screen will use: language, saved data, sound.
**Why (plain words):** Like the plumbing and wiring of a house: not visible, but if it's wrong everything leaks. Tested in isolation so the first game isn't debugging infrastructure.
**Depends on:** T-001, T-002

## Scope
1. `src/i18n`: `LanguageService` (`id` default, `en`), persisted through SaveStore, event on change, `phrases.json` (shared phrase ids → clip paths per language: where-is, great, try-again-gently, hooray, listen, goodbye…). UI string tables only for parent area (T-014) later; for now only the phrase manifest. Child-facing UI has no text.
2. `src/storage`: `SaveStore` with `schemaVersion`, typed `SaveData` (language, volume, per-category progress `{level, stars}`, profile placeholder object, parent settings), `load()` with migration chain and **corruption fallback** (bad JSON → reset to defaults, keep a `.bak` copy once), `save()` debounced, backend interface (`MemoryBackend` for tests, `WebStorageBackend` now; Capacitor Preferences backend arrives in T-011 via `platform/`).
3. `src/audio`: `AudioService` over a backend interface (`PhaserAudioBackend`, `FakeAudioBackend` for tests): `say(clips[])` sequential with 150 ms gaps and cancel-previous, `sfx(clip)`, `unlockOnFirstGesture()`, `pauseAll/resumeAll`, volume, `whenIdle()` promise. Missing clip → logs once in dev, resolves silently in production (child never sees an error) **and** is counted so tests can assert none were missing.
4. Wire all three in `main.ts` as plain constructed objects passed to scenes (no globals).
5. Unit tests with fake backends covering: migration v0→v1, corrupt save, language persistence, say-sequence order and gaps (fake timers), cancel mid-sequence, unlock behaviour, pause/resume.

## Out of scope
Game rules, scenes beyond a temporary debug button in BootScene (remove before PR or keep behind the dev flag), parent UI, Capacitor plugins, real recordings.

## Acceptance criteria
1. All tests pass; coverage ≥ 90% lines for `i18n`, `storage`, `audio` (thresholds committed).
2. Test proves a second `say()` cancels the first (no overlap) using fake timers, with the clip event log asserted exactly.
3. Test proves corrupt JSON yields defaults without throwing and writes a backup.
4. e2e: in Chromium with the placeholder pack, tapping the BootScene circle (dev flag) plays "name" clip of a pack item and the test asserts via the fake/spy backend that the correct clip key played in `id`, then switches language and asserts the `en` clip.
5. `check:policy` still passes; no `localStorage` use outside `storage/`.
6. No audio plays before the first user gesture (e2e asserts AudioContext state or the service flag).

## Needs from Gilang
Nothing.

## Prompt for Codex
```
Do ticket T-003 (docs/tickets/T-003-services.md) following AGENTS.md: LanguageService, SaveStore (versioned, migration, corruption fallback), AudioService (sequenced say(), cancel, unlock, pause/resume) behind backend interfaces with fakes, wired in main.ts without globals. Tests must be behavioural; thresholds committed. No game rules or parent UI.
```
