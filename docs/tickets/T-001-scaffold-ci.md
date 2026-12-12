# T-001 — App scaffold, CI and policy check

**Goal:** A new `app/` project (Vite + TypeScript + Phaser) that builds, is linted, type-checked and tested in CI, and shows one tappable test scene. No game yet.
**Why (plain words):** The foundation and the "inspector" that checks every later piece of work. If the inspector is weak, everything after it is unverified.
**Depends on:** –

## Scope
1. `app/` with `package.json` (**exact-pinned** versions, lockfile, Node 22 via `.nvmrc` and `engines`), Vite, TypeScript (`strict`, `noUncheckedIndexedAccess`), Phaser. Use the **latest stable Phaser 4.x**; record the exact version and the official release page in `docs/decisions/0001-phaser-version.md`, including the fallback rule: if Phaser 4 fails on Android WebView (checked in T-011), switch to the latest Phaser 3.
2. Folder skeleton exactly as `docs/ARCHITECTURE.md` §3 (empty folders with a `README.md` of two lines stating the module's purpose; no fake code).
3. ESLint (typescript-eslint) + Prettier. Module-boundary rules from ARCHITECTURE §4 implemented with `no-restricted-imports`/`import/no-restricted-paths`-style config, plus a unit test of the lint rules (a fixture that violates a boundary must fail lint).
4. Vitest with one real unit test (e.g. the typed event bus in `src/core`).
5. `src/scenes/BootScene.ts`: a full-screen soft-colour background and one large circle in the centre; tapping it changes its colour and plays nothing. No text.
6. `scripts/check-policy.ts` and `npm run check:policy`: fails if (a) `package.json` dependencies are outside the allow-list in ARCHITECTURE §5, (b) any known ad/analytics/crash SDK name appears in dependencies (list in the script), (c) source contains `fetch(`, `XMLHttpRequest`, `WebSocket`, `sendBeacon`, `http://` or `https://` literals outside `docs`/comments allow-list. Include tests proving it fails on a bad fixture.
7. Playwright e2e (`npm run e2e`): serves the built app, loads at the four sizes (390×844, 844×390, 800×1280, 1280×800), taps the circle, asserts the colour changed (read from the Phaser game object via a debug hook exposed **only** when `import.meta.env.DEV` or a `?test=1` build flag), fails on any console error/warning, saves screenshots to `app/e2e-output/`.
8. `.github/workflows/ci.yml`: on pull_request and push to main; steps: checkout, setup-node 22, `npm ci`, lint, typecheck, test, check:policy, build, e2e; uploads `e2e-output` and `dist` as artifacts.

## Out of scope
Capacitor, Android, content packs, audio, i18n, storage, animation, any game logic, touching the repo-root web game, GitHub Pages deployment.

## Acceptance criteria
1. From a clean clone: `cd app && npm ci && npm run lint && npm run typecheck && npm test && npm run check:policy && npm run build && npm run e2e` all exit 0 (paste tails; CI link for the head SHA).
2. `package.json` has no `^`/`~` ranges; `package-lock.json` committed.
3. A deliberate boundary violation (e.g. importing `phaser` in `src/games/x/rules/`) makes `npm run lint` fail — proven by a committed automated test, not a screenshot.
4. `check:policy` fails on a fixture that adds `@sentry/browser` and on one that calls `fetch(`; both proven by tests.
5. Four screenshots from CI show the same centred circle, not cropped, before and after the tap (8 images).
6. `docs/decisions/0001-phaser-version.md` exists with exact version, release URL, date and fallback rule.
7. No test is skipped; `grep -R "\.skip\|\.only" app/tests app/src` returns nothing.

## Evidence required in PR
CI run URL, command tails, 8 screenshots, the fixture tests' names.

## Needs from Gilang
Nothing.

## Prompt for Codex
```
Do ticket T-001 (docs/tickets/T-001-scaffold-ci.md) following AGENTS.md. Create app/ with Vite+TypeScript+Phaser (latest stable Phaser 4.x, exact pins), lint with boundary rules, vitest, check:policy, playwright e2e at 4 viewports, and .github/workflows/ci.yml. Verify the Phaser and Vite versions on npm/official docs and record them in docs/decisions/0001-phaser-version.md. Do not add Capacitor, content packs, audio or any game logic. Open a PR with the template, attach CI link and the 8 screenshots.
```
