# Review checklist (used by Claude on every builder PR)

**Stance:** assume the PR is wrong until the evidence shows otherwise. The builder's PR text is a *claim*; CI output, the diff and screenshots are *evidence*. Reviewer must **run or inspect**, not just read the description. A single red item in sections A–C blocks the PR.

Verdict format posted on the PR: `APPROVE` / `CHANGES REQUESTED` / `BLOCKED (needs Gilang)`, then the table below filled in with file:line references.

## A. Honesty and anti-corner-cutting (blockers)
| # | Check | How to verify |
|---|---|---|
| A1 | No test/lint/type check/CI step was disabled, skipped, deleted or loosened | `git diff main...` on `eslint.config.js`, `tsconfig*.json`, `vitest.config.ts`, `.github/workflows/*`, `package.json` scripts. Search diff for `.skip`, `.only`, `xit`, `xdescribe`, `todo(`, `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `as any`, `--passWithNoTests`, `continue-on-error`, `|| true`, `if: false`, lowered coverage thresholds |
| A2 | No stub passes as a feature: functions returning constants, empty handlers, mocked-away real logic, fake data hard-coded in shipped code | Read every new function body; search `TODO`, `FIXME`, `mock`, `stub`, `fake`, `lorem`, `placeholder`; every `TODO` must be `TODO(T-0XX)` and listed in the PR's "Not done" |
| A3 | Tests actually test behaviour: assertions exist, fail when the code is broken | Mutation spot-check: change one condition in the code under test, run tests, they must fail. Tests asserting only `toBeDefined()`/snapshots-of-everything are insufficient |
| A4 | Every acceptance criterion has a "Proof" cell that is real and *checkable* | Open each linked CI run/artifact; confirm it is for the PR's head commit SHA |
| A5 | Claims match the diff: nothing described that is not in the code; nothing in the code that is not described | Compare PR description to `git diff --stat` and file reads |
| A6 | Screenshots are genuine: taken from the build in this PR, at the sizes the ticket names, not mock-ups or reused older images | Check file metadata/timestamps, the e2e artifact from CI, and that UI matches the code (versions text, layout) |
| A7 | Version numbers, APIs, licences and policy statements are verifiable | Open the cited URL; reject invented APIs, versions not on npm, or policy quotes not on the cited page |
| A8 | Scope respected: nothing from the ticket's "Out of scope" appears; no unrelated refactors or file moves | `git diff --stat` vs. ticket scope list |
| A9 | Dependencies: only allow-listed, exact-pinned, lockfile updated, licence compatible (MIT/Apache/BSD/ISC), no install scripts surprises | `package.json` diff, `npm ls --prod`, `npm audit --omit=dev` summary |
| A10 | The PR says what is NOT done, and that matches reality | Reviewer tries two things the PR doesn't mention |

## B. Build and automated checks (blockers)
- [ ] CI green on the head commit: lint, typecheck, unit, validate:packs, check:policy, build, e2e
- [ ] Re-run locally or in a fresh clone when the change is risky: `npm ci && npm run lint && npm run typecheck && npm test && npm run build`
- [ ] No console errors/warnings in the e2e logs; no unhandled promise rejections
- [ ] New logic has unit tests; coverage for `content/`, `storage/`, `audio/`, `games/*/rules` did not drop

## C. Child-safety, policy, privacy (blockers)
- [ ] No network call, tracking/analytics/crash/ads SDK, account, outbound link or `INTERNET`/`AD_ID`/other permission added (inspect merged `AndroidManifest.xml` from the build artifact)
- [ ] No text-to-speech, no child-facing text; all words from packs/i18n in both languages
- [ ] Tap targets ≥ 96 dp (measured in e2e/layout test), no fail sound/red cross/timer shown to the child, no fast flashing
- [ ] Parent-only features are behind the gate; the gate question is randomized
- [ ] Save data contains no identifiers; nothing written outside SaveStore
- [ ] Back button / app background / audio focus behaviour as specified by the ticket

## D. Architecture and code quality
- [ ] Module boundaries respected (ESLint config unchanged; no new exceptions)
- [ ] Pure rules separated from Phaser; deterministic RNG injected
- [ ] Types: no `any`; public APIs typed; errors handled at boundaries (missing asset, corrupt save → graceful fallback, never a blank screen)
- [ ] Files < 300 lines, functions < 50; no dead code, no commented-out code, no duplicate logic that belongs in a shared module
- [ ] Naming and folder placement match `docs/ARCHITECTURE.md`
- [ ] Docs updated if behaviour/format changed (`CONTENT-PACKS.md`, `ARCHITECTURE.md`); ticket checklist ticked only for things truly done

## E. Visual and audio quality (Gilang has the final say; Claude checks the objective parts)
- [ ] Screenshots at phone portrait 390×844, phone landscape 844×390, tablet portrait 800×1280, tablet landscape 1280×800: nothing cropped, overlapped, off-centre, blurry, stretched; safe areas respected (notch, gesture bar)
- [ ] Art matches the style guide §5; consistent outline, eye style, light across all items shown
- [ ] Animation smooth in the recorded clip or trace: no jitter, no pop-in, no stuck states; idle motion calm (no more than ~1 attention-grabbing motion at a time)
- [ ] Audio: names audible in both languages, no clipping, no overlapping voices, no silence where a prompt is expected, no sound on wrong-tap that signals failure
- [ ] Placeholder assets are flagged and counted in the PR

## F. Android-specific (tickets from T-011 on)
- [ ] `applicationId`, `versionCode`/`versionName`, `targetSdk` (must be 36 or higher from 31 Aug 2026), `minSdk` as ticket states
- [ ] APK/AAB size within budget; ABI splits as expected
- [ ] Emulator screenshots (phone + tablet AVD) are included, from the CI artifact
- [ ] Release signing uses secrets only; no keystore or passwords in the repo or logs

## G. Evidence the reviewer must always ask for when missing
- CI run URL for the head SHA
- The four screenshots (when visible change)
- Command output tails for all `npm run` checks
- For Android tickets: artifact name of the APK/AAB and the manifest dump

## H. After approval
Reviewer posts the verdict; Gilang merges. Reviewer updates the ticket status in `docs/tickets/README.md` only after merge.

## Red-flag phrases in a PR description (trigger deeper checking)
"should work", "mostly", "basic implementation", "for now", "simplified", "will add later" (without a ticket id), "tested manually" (without recording), "all tests pass" (without a link), "no changes needed to tests", "temporary workaround", "looks good on my end".
