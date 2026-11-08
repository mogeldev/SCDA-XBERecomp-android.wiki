# Compatibility

**Testing prereleases, not stable.** Current documented release: [0.1.0-testing.7](https://github.com/mogeldev/SCDA-XBERecomp-android/releases/tag/v0.1.0-testing.7).

Phone gyro and follow-up behavior were user-confirmed on Adreno 710 in the pre-release test build. The exact testing.7 APK passed an in-place install/launcher check on Android 15 x86_64 emulator; it was not retested on physical ARM64 hardware. Broader sensor coverage and physical-controller gyro regression checks remain open.

## Recorded coverage

| Device | Result |
|---|---|
| Redmi Note 13 Pro 5G / Adreno 710 / Android 16 | On-device compilation and gameplay confirmed; touch controls tested. The Android 10 compatibility build was tested without apparent phone regressions. |
| Huawei AGS3K / Mali-G51 / Android 10 | **Experimental:** full first-run compilation, game launch and gameplay with good-looking visuals confirmed on the experimental testing.5-era build. |
| x86_64 emulator / Android 15 | Exact testing.6 APK installed, imported the new dual-ABI builder ZIP through the file picker and selected x86_64 correctly. The Windows-built library reached intro/title with private campaign assets. Campaign gameplay remains unverified. |

The previously problematic **level 1 → level 2 transition works repeatedly on the Adreno 710 phone** in the user's current build. The exact installed APK version for that follow-up was not recorded; the change responsible is unknown. This does not establish coverage of other transitions.

No further maintainer tablet testing is planned. Existing tablet results remain recorded, but tablet transitions and extended stability are unverified. Contributions from other testers are welcome.

## Mali-G51 workaround

An automatic shader-compiler workaround is enabled only for **ARM vendor `0x13B5`, GPU name `Mali-G51`, driver `0x04800000` (r18p0)**. This driver crashes on `NoPerspective` shader interpolation; the workaround reconstructs the intended screen-linear value without that qualifier. No debug flag is needed.

Other Mali models and driver versions keep the original shader path. They are **not** covered by the Mali-G51 result.

## Limits and open checks

- Campaign only: no co-op, versus or networking.
- Android 10 support remains experimental.
- On-device compilation is ARM64-only; x86_64 uses a matching Windows-builder game ZIP.
- Other Mali GPUs/drivers, physical x86_64 devices and 16-KiB page-size devices are untested.
- Exact testing.6 physical ARM64 validation, extended stability, x86_64 campaign gameplay, broader transitions, comprehensive visual comparisons and low-storage failure handling remain open.
- Import supports the formats listed in [Setup](Setup), but device coverage is not exhaustive across all archive variants and picker/error paths.

Detailed technical history and test scope remain in the versioned [port notes](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/ANDROID_PORT_NOTES.md) and [release notes](https://github.com/mogeldev/SCDA-XBERecomp-android/releases).
