# T-013 — Release signing and AAB pipeline

**Goal:** A signed Android App Bundle (`.aab`) built by GitHub Actions on demand, ready to upload to Google Play internal testing.
**Why (plain words):** Google Play only accepts a signed package. The signing key is like the app's passport; only you hold it, never the repo.
**Depends on:** T-012
**Needs from Gilang (Claude will guide each step in chat; none of these can be done by the builder):**
1. Create a Google Play developer account (one-time fee; identity verification takes days). **Start this early: it is the longest wait.**
2. Enrol in **Play App Signing** (default) and generate an **upload key**; store the keystore file safely **outside the repo** and back it up twice.
3. Add GitHub repo secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`.
4. Note: new personal accounts (created after 13 Nov 2023) must run a closed test with ≥ 12 testers for 14 continuous days before production access (support.google.com/googleplay/android-developer/answer/14151465). Recruit testers during T-014–T-017.

## Scope
1. `.github/workflows/android-release.yml`, triggered **manually** (`workflow_dispatch`) and on tags `v*`: runs all web checks, `validate:packs --release` (fails on placeholders), builds `bundleRelease`, signs with secrets, verifies with `jarsigner -verify`, uploads `.aab` + manifest + mapping/`debug-symbols` as artifacts. Secrets are never echoed; keystore decoded to a temp path and deleted in an `always()` step.
2. `versionCode` from the run number or a committed `version.json` (documented rule: must increase on every Play upload), `versionName` from the tag.
3. `docs/RELEASING.md`: step-by-step in plain language for Gilang: how to trigger a release, where to download the AAB, how to upload to internal testing, how to roll back.
4. Policy check on the AAB: `bundletool` dumps the manifest; zero permissions; `targetSdkVersion` ≥ 36; `debuggable=false`.

## Out of scope
Automatic upload to Play (can be added later with a service account), store listing (T-020), iOS.

## Acceptance criteria
1. A workflow run with a **throwaway test keystore** (generated in a dedicated test, not the real key) produces a signed AAB that `jarsigner -verify` accepts; shown in the log.
2. The workflow fails when a placeholder asset exists (demonstrated once on a branch).
3. No secret value appears in logs (search the log for the keystore password test value; zero hits) and no keystore file is committed (`git ls-files | grep -i keystore` empty).
4. `bundletool`-dumped manifest in artifacts shows `targetSdkVersion` ≥ 36, no permissions, `debuggable` false.
5. Real-key signing is confirmed by **Gilang's** first successful internal-testing upload (reviewer asks for the Play Console screenshot).

## Prompt for Codex
```
Do ticket T-013 (docs/tickets/T-013-release-signing.md) following AGENTS.md: a manual/tag-triggered GitHub Actions workflow that builds and signs a release AAB from secrets, fails on placeholder assets, verifies the signature and manifest with bundletool/jarsigner, and docs/RELEASING.md written for a non-technical owner. Never commit or print secrets. Test with a throwaway keystore only.
```
