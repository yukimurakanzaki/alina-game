# T-019 — Size and performance budgets in CI

**Goal:** The app stays small and smooth because CI refuses builds that bloat it.
**Depends on:** T-012

## Scope
1. `scripts/check-budgets.ts` + `npm run check:budgets` reading `budgets.json` (committed, with a rationale per number): total `dist/` size, per-pack size, largest texture dimension (≤ 2048), audio bitrate (≤ 128 kbps AAC; voice ≤ 64 kbps), number of texture files loaded by the first scene.
2. Android job: release AAB size and install size (via `bundletool get-size`) compared against budget; initial budget = measured value of the first passing build + 20%, written into `budgets.json` by the PR **with the measured number cited**.
3. Emulator performance smoke (phone AVD): cold start to first interactive frame, and median/95th percentile frame time while playing a scripted round; recorded in artifacts (`perf.json`), **informational** for emulator values but with a regression threshold of +30% against the previous main run stored as an artifact.
4. `docs/BUDGETS.md` explains each budget and how to change one (requires Gilang's approval line in the PR).

## Out of scope
Optimising the app (separate tickets if budgets are breached), real-device benchmarks.

## Acceptance criteria
1. `check:budgets` fails on three committed fixtures (oversized texture, high-bitrate audio, oversize dist) and passes on the real build.
2. Budget numbers in `budgets.json` each cite a measurement or an external limit.
3. `perf.json` artifact present on a CI run; the PR states plainly that emulator numbers are not device numbers.
4. No budget loosened in later PRs without a "BUDGET CHANGE" section approved by Gilang (a CI check on `budgets.json` diff requires the label `budget-approved`).

## Prompt for Codex
```
Do ticket T-019 (docs/tickets/T-019-budgets.md) following AGENTS.md: budgets.json with rationale, check:budgets with failing fixtures, AAB size checks via bundletool, an emulator perf smoke producing perf.json, and docs/BUDGETS.md. Do not optimise anything in this ticket.
```
