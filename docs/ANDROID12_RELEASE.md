# Android 1.1.1 / code12 — 01.12.2026.

User requested latest Salem iOS changes on Android plus APK and Google Play AAB. Build-only: no store upload/publication authorized or performed.

- Pinned clean source: `22dd484dd30049802afb63cf9f19b35b06f5fb8f`, branch `codex/ahmed-android12-ios11`, based on latest Salem iOS11 handoff `d1a9919` / application `f9a676af09f634b5aaeb818c9e1b0f8db49c0092`.
- All shared application code inherited unchanged; only added `ads-live-apk` packaging profile. Six languages, regional units, HRV, edition titles, menu/profile layout, detail fade, Personalize cleanup, audio recovery and five-spin ad behavior included.
- AAB: [23d7d1e6-7ac8-430f-86cc-8e0e44b1bc92](https://expo.dev/accounts/salemko/projects/random/builds/23d7d1e6-7ac8-430f-86cc-8e0e44b1bc92), `ads-live`, currently IN_QUEUE. This upload used no-VCS mode because EAS treats `EAS_NO_VCS=0` as enabled; remote Git SHA is therefore null. Local tree was clean at the pinned SHA and no application changes followed. Verify embedded generated HTML against the tested local file, and compare both artifact payloads before delivery; do not claim remote SHA metadata exists for AAB.
- APK: [bf71b5c1-30f5-4863-b98f-3f02e45e8c2a](https://expo.dev/accounts/salemko/projects/random/builds/bf71b5c1-30f5-4863-b98f-3f02e45e8c2a), `ads-live-apk`, currently IN_QUEUE. Remote SHA matches pinned source.
- Do not start duplicate jobs. Both version1.1.1/code12, correct existing package/project/signing configuration and live ads.

## Verification

Fresh isolated `npm ci`; 435/435 tests in67files, TypeScript, preview generation, Android live Hermes export (915 modules) and native config introspection PASS. Existing browser assertions run in temporary copies adapting only executable/screenshot paths for Windows:

- Six locales: five categories online, retained offline cache and cold installed reserve PASS.
- Regional auto DE/US/BA and persisted manual units independent of language, retained result and320px layout PASS.
- Menu/profile at390/320px in six locales: ordered sections,2x2 transparent actions, wrapping, clear/delete cancellation/privacy/share callbacks and web fallback PASS.
- Actual App.tsx boundary harness iOS/Android: renderer recovery, pending writes, stale callbacks, current state/language/region/build, stable ads and visible manual retry PASS.
- Central/category/repeat Spin: five completed spins, navigation without ad, next explicit Spin shows one ad, wheel waits for close PASS.
- Android generated manifest:1.1.1/code12, existing AppID, optional portrait feature, six native locales PASS.
- Existing signer SHA256 `67768f6f56b3d542ab700b91e3e2dce6f0682c4798fa908927d53593cde6ed6e` matches accepted earlier artifacts. December Free quota before builds0/30total,0/15Android,overage/estimated0. EAS inventory latest Android11/no12; Play inventory not independently refreshed.

Final artifacts/hashes/native validation will be appended after build completion. Physical Android QA remains pending. No iOS build, merge, public web/backend/database changes or store upload.
