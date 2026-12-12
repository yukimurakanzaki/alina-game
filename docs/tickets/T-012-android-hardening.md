# T-012 — Android hardening: manifest, back button, lifecycle, immersive mode, emulator screenshots

**Goal:** The Android app behaves like a proper toddler app: fullscreen, no stray permissions, sound stops when the phone is interrupted, the back button can't kick Alina out mid-play, and we have emulator screenshots proving phone + tablet layouts.
**Depends on:** T-011

## Scope
1. Release manifest contains **no** `<uses-permission>` entries at all (remove `INTERNET` for release by overriding in the release manifest; debug may keep what dev tools need). Add `tools:node="remove"` for `AD_ID` and any permission pulled in by libraries; `allowBackup="false"`; `usesCleartextTraffic="false"`; no exported components other than the main activity; no `queries` entries.
2. Immersive fullscreen (hide status/navigation bars with swipe-reveal) via `platform/`.
3. Back button: in game → return to home (not exit); on home → opens the parent gate hook (`TODO(T-014)`; until then ignore silently). No exit by accident.
4. Lifecycle: on pause (home button, call, screen off) pause all audio and animations; resume cleanly; no sound playing in the background (test via emulator `adb` events).
5. Orientation: portrait lock on phones (screen width < 600 dp); tablets free (D-4). Implemented in `MainActivity`/config, documented.
6. Audio focus: request transient focus; ducks/pauses when another app plays audio (verify plugin or small native patch; document).
7. Emulator job in CI (`reactivecircus/android-emulator-runner` or equivalent) with two AVDs — a phone (e.g. 1080×2400) and a tablet (e.g. 1600×2560) — that installs the debug APK, launches, takes screenshots of Home and Animals, runs a lifecycle test (home press → audio paused), and uploads screenshots + `logcat`.
8. `check:policy` for the **release** build manifest: zero permissions, no `AD_ID`, `allowBackup=false`.

## Out of scope
Signing, Play Console, parent gate, performance budgets (T-019).

## Acceptance criteria
1. Merged **release** manifest dump (from `./gradlew assembleRelease` unsigned or `bundleRelease` artifact) shows zero permissions; the policy check fails on a fixture that adds one.
2. Emulator screenshots: phone portrait + tablet portrait + tablet landscape of Home and Animals attached from CI artifacts.
3. Lifecycle test passes in CI: after `adb shell input keyevent KEYCODE_HOME`, the app reports `audio paused` through a test hook (or logcat marker) within 1 s; after relaunch, audio can play again.
4. `logcat` excerpt shows no `FATAL`, no WebView console errors during the run.
5. Back-button test: from a game scene, `KEYCODE_BACK` returns to Home and the process stays alive; on Home it does not exit.
6. Documented in `docs/decisions/0004-android-behaviour.md` with sources.

## Needs from Gilang
Physical-device check of back button and interruption (a phone call or alarm) — reviewer will ask.

## Prompt for Codex
```
Do ticket T-012 (docs/tickets/T-012-android-hardening.md) following AGENTS.md: remove all permissions in release, disable backup, immersive mode, back-button behaviour, lifecycle audio pause, audio focus, orientation rules, and CI emulator runs (phone + tablet AVD) producing screenshots, a lifecycle test and logcat. Prove the release manifest has zero permissions with a failing-fixture test.
```
