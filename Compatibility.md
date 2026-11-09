# Compatibility

[Home](Home) → Compatibility

**Current documented release: [0.3.0-testing.1](https://github.com/mogeldev/SCDA-XBERecomp-android/releases/tag/v0.3.0-testing.1)** — testing prerelease, not stable. Minimum Android 10 / Vulkan 1.1; ARM64 and x86_64 runtimes. Android 10 remains experimental.

## Current test coverage

| Device / build | Confirmed scope |
|---|---|
| Redmi Note 13 Pro 5G · Adreno 710 · Android 16 · test builds of 0.3.0-testing.1 source | User confirmed the Solo/Credits/Exit main menu, and FXAA/SMAA working with barely any performance impact. The exact release APK was not separately device-tested. |
| Android 15 x86_64 emulator (6 cores, 12 GB) · test build of 0.2.0-testing.3 source | User confirmed full ISO import through the file picker, on-device compilation and getting in-game. |
| Redmi Note 13 Pro 5G · Adreno 710 · Android 16 · test build of 0.2.0-testing.3 source | User confirmed full on-device compilation and getting in-game. |
| Redmi Note 13 Pro 5G · Adreno 710 · Android 16 · preceding 0.2.0 test builds | User confirmed fresh launcher setup/import/compilation/game start; Turnip gameplay without apparent visual issues; automatic GPU detection and switching back. Logs verified chip `0x07010000` and actual Turnip/manufacturer loading. |
| Android 15 x86_64 emulator · exact 0.2.0-testing.2 release APK | In-place installation, version, installed game retained, Turnip hidden, device-report preview shows "Not recorded" right after the update. Not checked on physical hardware. |
| Android 15 x86_64 emulator · exact 0.2.0-testing.1 release APK | In-place installation, launcher/version check, existing installed game retained, unsupported Turnip option hidden. This final-release check did not replay campaign gameplay or repeat import. |

**Neither final release APK (0.2.0-testing.1 / .2) was retested on physical hardware.** The phone result above concerns the preceding test builds. Supported-GPU detection is based on source tables, not physical testing of all listed devices.

## Earlier coverage (still limited to those builds)

| Device | Recorded result |
|---|---|
| Adreno 710 phone | On-device compilation, gameplay, touch controls and phone gyro were user-confirmed in earlier test builds. |
| Huawei AGS3K · Mali-G51 · Android 10 | Full first-run compilation, launch and gameplay with good-looking visuals confirmed on the experimental testing.5-era build. Not a new 0.2.0 test. |
| Android 15 x86_64 emulator · testing.6 | Normal file-picker import selected the correct ABI from the dual-ABI builder ZIP. Windows-built library reached intro/title with private campaign assets. Campaign gameplay remains unverified. |

The previously problematic **level 1 → level 2 transition** worked repeatedly on the phone. The exact installed version was not recorded and the responsible change is unknown. This does not establish coverage of other transitions.

No further maintainer tablet testing is planned. Historical tablet results are retained; broader community testing is welcome.

## Driver-specific behavior

### Turnip

Optional, ARM64 Adreno only, manufacturer remains default. Detection uses the exact bundled Mesa table. Only Adreno 710 is physically verified. See [Graphics and Turnip](Graphics-and-Turnip) for activation, recovery and the bounded ~11% single-scene result.

### Mali-G51

An automatic shader-compiler workaround applies only to **ARM vendor `0x13B5`, GPU name `Mali-G51`, driver `0x04800000` (r18p0)**. That driver crashes on `NoPerspective` interpolation; the workaround reconstructs the intended screen-linear value without the qualifier. No user setting is required.

Other Mali models/driver versions retain the original shader path and are not covered by this result. Turnip does not support Mali.

## Help extend this table

Use **Share device report** in the launcher, choose your result and submit it through GitHub (public) or share it another way. Reports are player-submitted evidence, not certification.

## Open coverage and limits

- Campaign only: no co-op, versus or networking. From 0.3.0-testing.1 the main menu no longer lists Coop or Versus.
- FXAA/SMAA cost was not measured per pass; Mali and weaker GPUs are untested.
- Local compilation works on ARM64 and x86_64 from 0.2.0-testing.3 (earlier: ARM64 only). Physical x86_64 devices remain untested.
- Other Adreno GPUs/firmware, other Mali drivers, physical x86_64 and 16-KiB devices remain unverified.
- Extended campaign/Turnip stability, other level transitions, comprehensive visuals, lifecycle/failure recovery and low-storage stress remain open.
- Supported import formats do not imply exhaustive testing of every archive variant, picker or error path.
- Phone gyro requires both sensors; broader sensor coverage and physical-controller gyro regression checks remain open.

[Release-specific evidence](https://github.com/mogeldev/SCDA-XBERecomp-android/releases) · [Technical history](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/ANDROID_PORT_NOTES.md) · [Troubleshooting](Troubleshooting)
