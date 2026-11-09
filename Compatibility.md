# Compatibility

**Current release: [0.3.0-testing.2](https://github.com/mogeldev/SCDA-XBERecomp-android/releases/tag/v0.3.0-testing.2)** — testing prerelease. Android 10+ / Vulkan 1.1, ARM64 and x86_64. Android 10 remains experimental.

## Tested scope

Results apply to the builds listed—not automatically to every newer APK.

| Device | Build / evidence | Confirmed |
|---|---|---|
| Adreno 710 | Pre-release 0.3.0-testing.2 test build; exported ZIP inspected | ZIP integrity, 13 game logs, README and Vulkan report; Turnip v4.5 recorded |
| Redmi Note 13 Pro 5G · Adreno 710 · Android 16 | 0.3.0-testing.1 test builds | Solo/Credits/Exit menu; FXAA/SMAA with little reported performance impact |
| Same phone | 0.2.0-era test builds | ISO import, on-device compilation, gameplay; Turnip/manufacturer switching and actual driver loading |
| Android 15 x86_64 emulator · 6 cores, 12 GB | 0.2.0-testing.3 test build | ISO import, local compilation and getting in-game |
| Android 15 x86_64 emulator | Exact 0.2.0-testing.1 / .2 APKs | In-place upgrade, retained game, launcher; Turnip hidden; .2 device-report preview |
| Huawei AGS3K · Mali-G51 · Android 10 | Experimental 0.1.0-testing.5-era build | First-run compilation, launch and gameplay with good-looking visuals |
| Adreno 710 phone | Earlier test builds | Touch controls and phone gyro |

**Exact 0.3.0-testing.1 / .2 release APKs were not separately device-tested.** The ZIP-export test does not cover picker/storage failures or setup-error capture on-device. Older builder-based emulator tests reached intro/title; the later on-device compilation test above reached in-game.

The phone's **level 1 → level 2 transition** worked repeatedly, but the exact build and responsible change were not recorded. Other transitions remain unverified.

## Driver limits

- **Turnip:** ARM64, source-listed Adreno chips; only Adreno 710 physically validated. [Selection, recovery and benchmark scope](Graphics-and-Turnip).
- **Mali-G51 workaround:** automatic only for ARM vendor `0x13B5`, GPU `Mali-G51`, driver `0x04800000` (r18p0). Avoids a `NoPerspective` shader-compiler crash by reconstructing screen-linear interpolation. Other Mali drivers retain the original path; Turnip cannot be used on Mali.

## Not established

- Other GPUs/firmware, physical x86_64 and 16-KiB page devices.
- Full campaign, all transitions, long-term Turnip stability or complete visual accuracy.
- FXAA/SMAA on Mali/weaker GPUs; per-pass AA timing.
- Every archive variant, picker, low-storage/error recovery or lifecycle case.
- Broad phone-sensor compatibility and physical-controller gyro regression coverage.

Campaign only; no co-op, versus or networking. No further maintainer tablet tests are planned; community results are welcome.

## Submit a result

Use launcher **Share device report**; for failures also [export logs](Launcher-and-Updates#export-error-logs). State the exact version, scene and driver. Reports are player evidence, not certification.

[Release evidence](https://github.com/mogeldev/SCDA-XBERecomp-android/releases) · [Technical history](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/ANDROID_PORT_NOTES.md)
