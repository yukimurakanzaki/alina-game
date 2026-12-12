# T-021 — iOS (parked, not scheduled)

Not for the builder yet. Listed so the architecture keeps the door open and nobody starts it by accident.

**What it will need:** Apple Developer Program account (paid yearly), `@capacitor/ios` + `ios/` project, a macOS GitHub Actions runner for builds, an App Store Kids Category review (stricter than Google's: no third-party analytics or ads, parental gate, privacy "Data Not Collected"), iOS audio session handling (silent switch behaviour, interruptions), `.m4a` audio already compatible, safe-area and orientation checks on iPhone and iPad sizes, TestFlight beta.

**Door-open rules until then:** all native calls only through `src/platform/`; no Android-only assumptions in `src/` outside `platform/`; audio formats iOS-safe (m4a AAC); no dependency that lacks iOS support.

**Do not do:** add `@capacitor/ios`, create `ios/`, or write iOS-specific code.

**Trigger to schedule:** Gilang says "start iOS" after the Android production release.
