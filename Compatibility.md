# Compatibility

**Current release: [0.3.0-testing.2](https://github.com/mogeldev/SCDA-XBERecomp-android/releases/tag/v0.3.0-testing.2)** — testing prerelease. Android 10+ / Vulkan 1.1, ARM64 and x86_64. Android 10 remains experimental.

## Tested scope

Each device appears once, with its latest tested build. Earlier feature checks are marked separately; they were not all repeated on that build.

| Device | Latest tested build | Confirmed |
|---|---|---|
| [Xiaomi Redmi Note 13 Pro 5G](https://www.gsmarena.com/xiaomi_redmi_note_13_pro-12581.php) · Snapdragon 7s Gen 2 / Adreno 710 · Android 16 | 0.3.0-testing.2 | ZIP log export validated; Turnip v4.5 recorded. Earlier builds: import/compile/gameplay, driver switching, touch/gyro, Solo/Credits/Exit menu and FXAA/SMAA. |
| [MANGMI AIR X](https://mangmi.com/products/mangmi-air-x) · Snapdragon 662 / Adreno 610 | 0.3.0-testing.2 | User reports working with Turnip. Manufacturer lists Android 14; tested OS version, Turnip version and detailed test scope not supplied. |
| [POCO X6](https://www.gsmarena.com/xiaomi_poco_x6-12723.php) (23122PCD1G) · Snapdragon 7s Gen 2 / Adreno 710 · Android 16 | 0.3.0-testing.2 | User confirms the same features as Redmi Note 13 Pro 5G: ZIP log export, Turnip v4.5, import/compile/gameplay, driver switching, touch/gyro, Solo/Credits/Exit menu and FXAA/SMAA. |
| [REDMAGIC 11 Pro (Global)](https://www.gsmarena.com/zte_nubia_redmagic_11_pro_5g_int-14277.php) · Snapdragon 8 Elite Gen 5 / Adreno 840 | - | Reported working. Specs list Android 16; tested OS version, app version, driver and detailed test scope not supplied. |
| [Xiaomi Mi 9T Pro](https://www.gsmarena.com/xiaomi_mi_9t_pro-9791.php) · Snapdragon 855 / Adreno 640 | - | Reported working. Tested Android version, app version, driver and detailed test scope not supplied. |
| [Huawei MatePad T 10s](https://www.gsmarena.com/huawei_matepad_t_10s-10494.php) (AGS3K) · Kirin 710A / Mali-G51 MP4 · Android 10 | 0.1.0-testing.5 | First-run compilation, launch and gameplay with good-looking visuals |

**The exact 0.3.0-testing.2 release is user-confirmed working on MANGMI AIR X and POCO X6.** The Redmi results concern pre-release test builds, not separate checks of the exact 0.3.0-testing.1 / .2 release APKs. The ZIP-export test does not cover picker/storage failures or setup-error capture on-device.

The phone's **level 1 → level 2 transition** worked repeatedly, but the exact build and responsible change were not recorded. Other transitions remain unverified.

## Driver limits

- **Turnip:** ARM64, source-listed Adreno chips; Adreno 710 physically validated; Turnip also user-reported working on MANGMI AIR X (Adreno 610). [Selection, recovery and benchmark scope](Graphics-and-Turnip).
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
