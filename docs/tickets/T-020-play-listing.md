# T-020 — Play listing assets, privacy policy page, Families and Data Safety answers

**Goal:** Everything Google Play asks for, prepared and consistent with what the app really does.
**Depends on:** T-013
**Shared work:** Claude writes the policy answers and checks them against the build; Codex produces the screenshot automation and the privacy-policy page; Gilang approves wording and images and does the Play Console data entry.

## Scope
1. `docs/store/listing-id.md` and `listing-en.md`: title (≤ 30 chars), short description (≤ 80), full description (≤ 4000), written in plain, honest language; no claims the app doesn't meet; no "best/free/#1" superlatives.
2. `docs/store/play-forms.md`: answers for **Target audience and content** (children under 5), **Families Policy** self-certification checklist mapped to evidence in the repo (no ads, no tracking, parent gate, no outbound links, permissions none), **Data safety** ("no data collected or shared", with the technical proof: no INTERNET permission, no SDKs), **Content rating questionnaire**, **AI-generated content** disclosure; **each answer cites the official Play help page URL checked on the date written**.
3. `site/privacy/index.html` (+ `id`/`en`) deployed under Pages at `/privacy/` by the workflow from T-010: plain-language policy stating no data collection, local-only saves, contact email (Gilang provides), date, no third parties.
4. Screenshot automation: `npm run store-screenshots` produces Play-spec phone and 7"/10" tablet screenshots from the e2e harness at required sizes into `docs/store/screenshots/`, 2–8 per device type, no device frames, no overlaid text unless Gilang approves; plus the 512×512 icon and 1024×500 feature graphic generated from approved art (Gilang supplies source art; builder resizes only).
5. Adaptive icon final art replacing the placeholder (from Gilang's approved art).

## Out of scope
Uploading to Play Console, paid features, ads, remote content.

## Acceptance criteria
1. A script checks every claim in `play-forms.md` that is machine-checkable (permissions = 0, no network code, targetSdk, minSdk) against the built AAB and fails if any is false.
2. Screenshot files exist at the exact pixel sizes Play requires (script verifies dimensions against a table that cites the Play help page).
3. Privacy page is reachable at the Pages URL (checked after merge) and contains the contact email provided by Gilang.
4. Wording reviewed by Gilang: reviewer posts the final texts for approval before merge.
5. Every policy statement has an official URL and date; unverified items marked "UNVERIFIED — ask Gilang/Play support".

## Needs from Gilang
Contact email for privacy policy, developer name, approved art/screenshot choices, final listing wording, the 12-tester list (T-013 note).

## Prompt for Codex
```
Do the code parts of ticket T-020 (docs/tickets/T-020-play-listing.md) following AGENTS.md: the privacy page under site/privacy deployed by the Pages workflow, store screenshot automation with dimension verification, and a script verifying machine-checkable claims in docs/store/play-forms.md against the built AAB. Do not write policy claims you cannot cite; leave marked placeholders for Claude's review.
```
