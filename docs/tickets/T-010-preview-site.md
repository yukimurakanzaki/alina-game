# T-010 — Preview site on GitHub Pages (`/next/`)

**Goal:** Gilang can open the new app on Alina's phone from a link, before any Android build, while the old game stays live at the same address.
**Why (plain words):** The fastest way to *feel* the prototype. The old game remains the safe version Alina plays today.
**Depends on:** T-009
**Needs from Gilang (one-time, 2 minutes):** GitHub repo → Settings → Pages → *Build and deployment* → Source: **GitHub Actions**. (Claude cannot do this; GitHub refuses it from here.) Until done, the workflow can be merged but will not publish.

## Scope
1. `.github/workflows/pages.yml` on push to `main`: builds `app/` with `base: '/alina-game/next/'`; assembles `_site/` = the **legacy root files exactly as they are on main** (index.html, sw.js, manifest.webmanifest, icons, README excluded) + `app` build at `_site/next/`; deploys with the official `actions/upload-pages-artifact` and `actions/deploy-pages`.
2. The `next` build must register its own service worker with a different scope/cache name so it never interferes with the legacy PWA (`sw.js` untouched). If no service worker is added to `next`, document that.
3. A check in CI that `_site/index.html` is byte-identical to the repo-root `index.html` (diff in workflow log).
4. `docs/preview.md`: how Gilang opens it, installs it to the home screen separately ("Dunia Alina Next" short_name via the app's own manifest in `next/`), and rolls back (revert the workflow commit).
5. Open `https://yukimurakanzaki.github.io/alina-game/` and `/next/` after the first deploy and record the HTTP status and a screenshot in the PR **after merge** (comment).

## Out of scope
Custom domains, changing the legacy game, Capacitor, release builds.

## Acceptance criteria
1. Workflow run on the PR branch (build job only, deploy skipped for non-main) is green; `_site` tree listing shown in the log.
2. Byte-identity check for legacy files passes (and fails in a test run with a modified copy — shown once in the PR).
3. After merge: `/` still serves the legacy game and `/next/` serves the new app (evidence by Claude at review time, not by the builder's claim).
4. `/next/` manifest has a different `id`/`start_url`/`scope` from the legacy one.

## Prompt for Codex
```
Do ticket T-010 (docs/tickets/T-010-preview-site.md) following AGENTS.md: a GitHub Pages workflow that publishes the legacy game unchanged at / and the new app at /next/, with a byte-identity check on legacy files and a separate manifest scope for /next/. Do not modify the legacy files. Note in the PR that the owner must switch Pages source to GitHub Actions.
```
