# T-011 — Capacitor Android project + debug APK built by CI

**Goal:** The game runs as a real Android app; GitHub Actions produces a debug APK Gilang can install on Alina's phone.
**Why (plain words):** The first time the game is a real app icon on a real phone. This is also where we find out if our engine choices (Phaser 4, WebView) behave on Android.
**Depends on:** prototype review gate (T-010 approved by Gilang)
**Needs from Gilang:** **D-1** `applicationId` (permanent once published) and the app's display name(s). Do not guess; if missing, the ticket is blocked.

## Scope
1. Add `@capacitor/core`, `@capacitor/cli`, `@capacitor/android`, `@capacitor/app`, `@capacitor/preferences`, `@capacitor/status-bar` at the **latest stable Capacitor major** (verify at capacitorjs.com; Capacitor 8 needs Node 22+), exact pins. `capacitor.config.ts` with `appId`, `appName`, `webDir: 'dist'`, no server URL.
2. `cap add android`; commit `android/` (without build outputs, with a correct `.gitignore`).
3. `src/platform/`: `capacitor.ts` exposing `isNative`, `onBackButton`, `onPause/onResume`, `setImmersive`, `PreferencesBackend` for SaveStore (Preferences on native, web storage in browser). Only `platform/` imports `@capacitor/*` (lint-enforced, already in T-001).
4. `.github/workflows/android-debug.yml` (on PR touching `app/` or `android/`, and manual): setup-node 22, setup-java (JDK version as required by the Android Gradle Plugin used — verify in docs), `npm ci`, `npm run build`, `npx cap sync android`, `./gradlew assembleDebug`, upload `app-debug.apk` + merged manifest dump as artifacts.
5. `targetSdk`/`compileSdk` = API 36 (Google Play rule from 31 Aug 2026); `minSdk` per Capacitor's default unless a lower value is justified in the PR with a source.
6. App icon and splash: use existing `icon-512.png` adapted as adaptive-icon placeholder (flagged placeholder; real icon in T-020).
7. Record in `docs/decisions/0003-android-baseline.md`: versions of Capacitor, AGP, Gradle, JDK, SDK levels with source URLs.

## Out of scope
Release signing, Play Console, permissions hardening beyond removing what's unneeded (T-012), parent gate, iOS.

## Acceptance criteria
1. CI builds `app-debug.apk`; artifact present; `applicationId` in the merged manifest equals D-1 (shown by manifest dump).
2. `check:policy` extended to parse the merged manifest in CI: fails on `INTERNET` and any permission (debug may keep `INTERNET` **only** if Capacitor's debug manifest requires it, and the PR says so; the release check arrives in T-012).
3. All web checks still green; Phaser/Capacitor/Gradle versions in the decision doc match the lockfiles (script compares).
4. **Manual proof by Gilang** (reviewer asks for it, builder can't claim it): installs the APK on Alina's phone, game starts, taps work, audio plays; Gilang replies with a photo/short video. Until then the PR is labelled `needs-device-proof` and cannot be merged by the reviewer's approval alone.
5. If Phaser 4 fails on Android WebView, the PR does not hide it: it reports the failure and proposes the fallback from `docs/decisions/0001-phaser-version.md`.

## Prompt for Codex
```
Do ticket T-011 (docs/tickets/T-011-capacitor-android.md) following AGENTS.md. Use the applicationId and app name Gilang provides (ask in a draft PR if missing, do not invent). Add Capacitor (latest stable, exact pins, verify requirements in the official docs), commit android/, add the platform/ wrapper and a GitHub Actions workflow that builds and uploads a debug APK and the merged manifest. Targets API 36. Report honestly anything you could not verify.
```
