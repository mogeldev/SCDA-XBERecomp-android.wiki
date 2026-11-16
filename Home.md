# SCDA Android — Player guide

Original-Xbox **Splinter Cell: Double Agent** on Android. Campaign only: Solo, Credits and Exit; no co-op, versus or networking. Bring your own supported game; no game content included.

**[Download 1.0.0](https://github.com/mogeldev/SCDA-XBERecomp-android/releases/tag/v1.0.0)** — stable release. Android 10+ (10 experimental), ARM64 / x86_64, Vulkan 1.1.

## Guides

| Guide | Contents |
|---|---|
| [Setup](Setup) | Requirements, game hashes, formats, import and compilation |
| [Launcher and updates](Launcher-and-Updates) | Menu actions, ZIP log export, device reports, safe updates |
| [Controls](Controls) | Controller, touch and gyro |
| [Graphics and Turnip](Graphics-and-Turnip) | Resolution, anti-aliasing, filtering and driver selection |
| [Compatibility](Compatibility) | Tested devices and known limits |
| [Troubleshooting](Troubleshooting) | Recovery, errors and bug reports |

**Updating? Install over the existing app.** Uninstalling or clearing app data deletes saves/settings. A working installation needs no reimport for an ordinary update.

## Recent changes

| Version | Changes |
|---|---|
| 1.0.0 | Stable release: the 1.0.0-rc.1 build promoted unchanged; project complete |
| 1.0.0-rc.1 | First release candidate; same code as 0.4.0-testing.2 |
| 0.4.0-testing.2 | Fixes skipping/clicking menu music (looping-buffer position) |
| 0.4.0-testing.1 | Narrow render-pass barrier by default on Mali GPUs; GPU SYNC option (Automatic / Relaxed / Strict); Y help for settings |
| 0.3.0-testing.2 | Launcher **Export error logs (ZIP)**; saved setup errors |
| 0.3.0-testing.1 | SMAA default, FXAA/off option, 4x anisotropic default, quiet startup update check, Solo/Credits/Exit menu; Windows builder retired |
| 0.2.0-testing.3 | On-device compilation on x86_64 as well as ARM64 |

[Full release notes](https://github.com/mogeldev/SCDA-XBERecomp-android/releases). Downloads contain APK, corresponding source and SHA-256 checksums — **no Windows builder**.

## Development and credits

[Build](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/android/BUILDING.md) · [Tests](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/android/tests/README.md) · [Port notes](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/ANDROID_PORT_NOTES.md) · [Release policy](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/RELEASING.md)

Based on [TGP482's SCDA-XBERecomp](https://github.com/TGP482/SCDA-XBERecomp); use upstream for PC. Thanks to TGP482 and its contributors. Optional Turnip builds: [Vauzi-17/710](https://github.com/Vauzi-17/710); loading uses libadrenotools and volk.
