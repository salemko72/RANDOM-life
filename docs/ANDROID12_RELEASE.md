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

## Final result — both FINISHED, downloaded and verified

The queued status above is historical. Both builds completed successfully on 01.12.2026. [Draft PR7](https://github.com/salemko72/RANDOM-life/pull/7) and [safe machine-readable proof](reviews/android12-release-2026-12-01.json).

| Artifact | Bytes | SHA256 |
| --- | ---: | --- |
| LifeSpinner-1.1.1-12-live.apk | 92,541,372 | `370a925900439ca5c9ff6d2a89e9e3b31f25b8fffea615e4a93051107efabd31` |
| LifeSpinner-1.1.1-12-live.aab | 67,141,415 | `0af2cbb7172c8f43f4a33c8f2c9eee0150e7ab2763eb85794c484a083019e125` |

Local files: workspace sibling `output/android-release-2026-12-01/`, with SHA256.txt, RELEASE.txt, release notes and validation evidence. Binary artifacts are not committed or publicly deployed.

- AAB bundletool validation and JAR signature PASS; APK apksigner v2 and 16KB ZIP alignment PASS. Both use the existing certificate SHA256 listed above.
- Both manifests confirm package `com.salemko.randomlife`, version1.1.1/code12, minSdk24/targetSdk36 and AD_ID. AAB confirms portrait remains optional as a hardware feature, portrait activity, correct Android AdMob AppID and delayed measurement.
- All32 native64-bit libraries per artifact pass16KB ELF alignment. Google guidance checks arm64-v8a/x86_64, not32-bit libraries: https://developer.android.com/guide/practices/page-sizes.
- Both embedded HTML payloads are byte-identical to tested generated source:17,839,785bytes, SHA256 `798aa29aed5750c781e501c3e0f517d7b2977b4ed35089cbae2d7295bab8433d`. APK resource optimization renames the HTML to `res/SP.html`; equality was verified by content hash.
- Both native Hermes bundles are byte-identical:2,235,304bytes, SHA256 `a8f8fe2f402da847be8299bd163d0acaf14385b57e796ba99f775613796459e6`. This links the no-VCS AAB payload to the APK whose remote Git SHA matches the pin. No remote AAB SHA metadata is invented.
- GMA25.5/UMP4 verified in both artifacts. Live profiles and original Android units retained. Free usage after completion2/30total,2/15Android,overage0,estimated0.
- Additional all-five-category detail fade/Back hit testing at320/390px PASS. No Android device attached (`adb devices -l` empty); physical Android QA remains pending.

No iOS build, merge, public web/backend/database changes, Google Play upload/submission or store publication occurred. The files satisfy the build-only request; store approval and physical QA are separate.
