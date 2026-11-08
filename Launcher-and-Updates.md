# Launcher and updates

[Home](Home) → Launcher and updates

## New launcher (0.2.0-testing.1)

The native **SCDA - Android** launcher runs in landscape. Touch a menu row or use controller/keyboard focus to select it. Long pages and notices can be scrolled; Back returns to the previous page.

| Entry | Purpose |
|---|---|
| **Play** | Launch an installed game |
| **Import game file / ZIP** | Open Android's document picker when setup is needed |
| **Extracted folder** | Select a game folder on devices supporting local compilation |
| **Compile / resume** | Resume pending local compilation using verified work |
| **Vulkan driver** | Select Manufacturer or experimental Turnip; only shown on eligible devices, or for recovery when Turnip remains selected |
| **Check for updates** | Contact GitHub on request and offer the newer release page |
| **Requirements** | Browse game, setup, storage, device, controls and data guidance |
| **Licenses** | Browse actual packaged notices and open their full text |

The menu adapts to the installation state. Once the game is installed, import choices are hidden. Import does not overwrite an existing game folder. The driver option is not available on Mali or x86_64.

## During setup

Keep the app open. Progress reflects real import/compiler work; percentages are only shown when known. Back requests cancellation. Verified compiler objects can be reused by **Compile / resume**; interrupted extraction may require choosing the input again.

After successful setup, the game launches automatically. See [Setup](Setup) for supported formats, space requirements and the Windows-builder alternative.

## Update safely

1. Open **Check for updates**, or visit [GitHub Releases](https://github.com/mogeldev/SCDA-XBERecomp-android/releases).
2. Download the new APK. Testing versions are prereleases; they are not stable releases.
3. Install it **over the existing app**, using the same signing certificate.
4. Open the app and choose **Play**. An ordinary APK update does not require reimporting or recompiling a working installation.

The update check does not download or install anything automatically. It includes prereleases and contacts GitHub only when requested.

**Never uninstall or clear app data to bypass an update problem.** That deletes saves/settings. If Android reports a signing mismatch, obtain a compatible APK instead. Published certificate SHA-256:

`1be501578a55867ac0b1fc488d516d33c07d14cfab2b43a69b8ace81e9cb8233`

For a **new prebuilt import**, the Windows builder version must match the app. Existing installed games are not rejected merely because the app was updated. Older unversioned ZIP formats remain supported where compatible.

## Notices and corresponding source

**Licenses** displays packaged text, not mockup placeholders. Release downloads include a corresponding-source bundle covering the distributed toolchain materials and the additional pinned Turnip/loader sources.

Turnip binary provenance is based on upstream release metadata and its embedded Mesa revision; it has not been independently rebuilt byte-for-byte. [Technical provenance record](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/tools/turnip/SOURCES.md).

[Next: Controls](Controls) · [Troubleshooting](Troubleshooting)
