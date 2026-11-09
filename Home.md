# SCDA Android — Player guide

Unofficial Android port of the **original-Xbox Splinter Cell: Double Agent recompilation**. Campaign only. Bring your own supported Xbox game; no game content is included.

**Current release: [0.3.0-testing.1](https://github.com/mogeldev/SCDA-XBERecomp-android/releases/tag/v0.3.0-testing.1)** — testing prerelease, not stable. One APK supports **ARM64 + x86_64**. Android 10 remains experimental.

## Start here

| Step | Guide | What you will find |
|---|---|---|
| 1 | [Setup](Setup) | Device requirements, supported game hashes, import and on-device compilation |
| 2 | [Launcher and updates](Launcher-and-Updates) | New launcher, compilation/resume, safe updates and license notices |
| 3 | [Controls](Controls) | Controller, touch controls and phone gyro aiming |
| 4 | [Graphics and Turnip](Graphics-and-Turnip) | Resolution, optional driver selection, detection and recovery |
| 5 | [Compatibility](Compatibility) | Tested devices, version-specific evidence and open coverage |
| 6 | [Troubleshooting](Troubleshooting) | Common errors and what to include in bug reports |

**Updating? Install over the existing app. Do not uninstall or clear app data:** that deletes saves/settings. A working game installation does not need reimporting for an ordinary update.

## What's new

**0.3.0-testing.1:** new **ANTI-ALIASING** option (SMAA by default, FXAA, off) with barely any performance impact on Adreno 710, **4x anisotropic filtering** by default, a quiet update check at app start (shown only when a newer release exists), and a main menu with only Solo, Credits and Exit. **The Windows builder is retired**; setup compiles on the device. See [Graphics and Turnip](Graphics-and-Turnip#anti-aliasing-and-texture-filtering).

**0.2.0-testing.3:** **on-device compilation on x86_64**, like ARM64 — the Windows builder is now optional everywhere. The APK is about 219 MB because it carries compiler tools for both architectures. See [Setup](Setup#compile-on-your-device).

**0.2.0-testing.2:** manual **Share device report** in the launcher — preview, then share or open a GitHub issue draft. Nothing is sent automatically. See [Launcher and updates](Launcher-and-Updates#share-device-report).

**0.2.0-testing.1:**

- Native landscape launcher inspired by the in-game menus, with requirements categories and a license reader.
- Optional bundled **Turnip universal v4.5** with supported-Adreno detection. Manufacturer driver remains default; full app restart required when switching.
- About **11% higher sampled FPS in one stationary Adreno 710 scene**, not a general performance guarantee. See [test scope](Graphics-and-Turnip#measured-result).

## Downloads and support

[Release downloads and checksums](https://github.com/mogeldev/SCDA-XBERecomp-android/releases) · [Report a bug](https://github.com/mogeldev/SCDA-XBERecomp-android/issues)

Each release includes the APK, corresponding-source bundle and checksums. The Windows builder is retired from 0.3.0-testing.1. Never distribute player-generated game ZIPs or game libraries.

## Developer documentation and credits

Engineering documentation remains versioned in the main repository:

[Android build](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/android/BUILDING.md) · [Tests](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/android/tests/README.md) · [Port notes](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/ANDROID_PORT_NOTES.md) · [Release policy](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/RELEASING.md)

Based on [TGP482's upstream project](https://github.com/TGP482/SCDA-XBERecomp). Thanks to TGP482 and its contributors. For PC, use the upstream project; this fork focuses on Android. Optional Turnip builds are provided by [Vauzi-17/710](https://github.com/Vauzi-17/710); loading uses libadrenotools and volk.
