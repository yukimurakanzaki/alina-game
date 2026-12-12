# AGENTS.md — rules for any AI builder working in this repo

You are the **builder**. Claude is the **architect and reviewer**. Gilang is the **owner** and merges. Your work will be checked against `docs/REVIEW-CHECKLIST.md`, line by line, by someone who does not trust claims without proof. Write your PR so that review is easy and honest.

## What this project is
A bilingual (Bahasa Indonesia default, English) game app for a 3-year-old girl, Alina, shipping to Google Play (Android first, iOS later). Visual and audio quality are the main product. A 3-year-old cannot read, cannot recover from frustration, and will tap everything.

## Read these first, every task
1. `docs/ARCHITECTURE.md` — what the pieces are and which module may talk to which.
2. `docs/CONTENT-PACKS.md` — the data format for animals, home items, etc.
3. Your ticket in `docs/tickets/` — scope, acceptance criteria, out-of-scope list.
4. `docs/ART-STYLE-GUIDE.md` — only when touching art.

If the ticket and the architecture disagree, **stop and ask** in the PR description (open it as a draft). Do not choose silently.

## How to work
- **One ticket = one branch = one pull request.** Branch name: `ticket/T-0XX-short-name`. Never push to `main`. Never merge your own PR.
- Do **only** what the ticket's Scope says. Anything in "Out of scope" is forbidden in this PR, even if it looks helpful. Found something else worth doing? Write it under "Follow-ups" in the PR; do not do it.
- Use the PR template (`.github/pull_request_template.md`). Fill every section. Empty or "N/A" sections need a reason.
- Commit in small steps with clear messages.

## Hard rules (a violation means the PR is rejected, not fixed up)
1. **No stubs presented as features.** If something is not finished, it must be visibly marked `TODO(T-0XX)` in code, listed under "Not done" in the PR, and must not be described as working anywhere.
2. **No weakening checks.** Do not disable, skip, delete, or loosen a test, lint rule, type check, coverage threshold, or CI step to get green. If a check is wrong, say so in the PR and let the reviewer decide.
3. **No unproven claims.** "Works", "tested", "looks good", "fast" need evidence: a CI run link, a command output, or a screenshot at the sizes the ticket names. No evidence = not done.
4. **No invented facts.** Do not invent library APIs, versions, licences, Play policy, or file formats. Look them up in official docs, cite the URL in the PR, and pin exact versions. If you cannot verify, say "unverified" and ask.
5. **No scope creep in dependencies.** Allowed runtime dependencies are listed in `docs/ARCHITECTURE.md` §Dependencies. Adding one needs the ticket to say so.
6. **No tracking, ads, analytics, crash-reporting SDKs, accounts, network calls, or outbound links** in the app. This is a children's app under Google Play Families policy. CI enforces this (`npm run check:policy`).
7. **No text-to-speech and no hard-coded user-facing strings in code.** All words the child hears or sees come from content packs or `src/i18n/`, in both languages, with recorded audio (see `docs/CONTENT-PACKS.md`). Placeholder assets must be flagged `"placeholder": true`; release builds fail on placeholders.
8. **Respect module boundaries** in `docs/ARCHITECTURE.md` §Boundaries. ESLint enforces them; do not add exceptions.
9. **Child-safety UX rules** (never break): tap-only, targets at least 96 dp, no timers or countdowns visible to the child, no fail sounds or red crosses, no text the child must read, no flashing faster than 3 times per second, max one new thing on screen per instruction, sessions end gently.
10. **Never touch the live web game** at the repo root (`index.html`, `sw.js`, `manifest.webmanifest`, icons) unless a ticket says so. Alina plays it today.

## Commands (once T-001 is merged; all run from `app/`)
```
npm ci
npm run lint          # eslint incl. module-boundary rules
npm run typecheck     # tsc --noEmit, strict
npm test              # vitest unit tests
npm run validate:packs   # content-pack schema + audio/art coverage for both languages
npm run check:policy     # no network/tracking/forbidden deps
npm run build
npm run e2e           # playwright, also writes screenshots to app/e2e-output/
```
All must pass before you open the PR. Paste the final summary lines of each into the PR.

## Coding standards (short form; full in ARCHITECTURE.md)
TypeScript `strict`, no `any` (use `unknown` + narrowing), no `@ts-ignore`/`@ts-expect-error` without a linked reason. Pure game rules live in `src/games/*/rules` with no Phaser imports and have unit tests. Names in English; user-visible words only via i18n/packs. Files under 300 lines; functions under 50. Comments explain *why*, not *what*. Every public function in `src/content`, `src/storage`, `src/audio` has a unit test.

## When blocked
Say so plainly in the PR: what you tried, what failed, the exact error. A truthful "blocked" is always better than a fake "done". You will not be penalised for it; you will be for hiding it.
