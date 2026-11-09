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
| **Check for updates** | Contact GitHub and offer the newer release page; the launcher also checks quietly at each start (0.3.0-testing.1+) |
| **Requirements** | Browse game, setup, storage, device, controls and data guidance |
| **Licenses** | Browse actual packaged notices and open their full text |
| **Share device report** | Preview a compatibility report, then share it or open a GitHub issue draft (0.2.0-testing.2+) |

The menu adapts to the installation state. Once the game is installed, import choices are hidden. Import does not overwrite an existing game folder. The driver option is not available on Mali or x86_64.

## Share device report

Available from 0.2.0-testing.2. Nothing is sent automatically and there is no upload server.

1. Choose **Share device report**. A preview shows exactly what will be included.
2. Pick your result — not tested / starts / gameplay works / graphics issues / crashes — and add optional notes (max. 600 characters).
3. Choose **Share** (Android share menu), **Review on GitHub** (editable issue draft in your browser; you submit it yourself) or **Cancel**.

**Included:** app version, manufacturer/model, Android version, processor type, selected Vulkan driver, Turnip eligibility, and the GPU/Vulkan/driver actually used at the last game start. Before the first game start after an install or update it says *Not recorded*. **Not included:** device IDs, accounts, file paths, logs, saves or game files.

GitHub issues are **public and linked to your account** — keep personal information out of the notes. A report is evidence from one player, not proof of full compatibility.

## During setup

Keep the app open. Progress reflects real import/compiler work; percentages are only shown when known. Back requests cancellation. Verified compiler objects can be reused by **Compile / resume**; interrupted extraction may require choosing the input again.

After successful setup, the game launches automatically. See [Setup](Setup) for supported formats and space requirements.

## Update safely

1. Open **Check for updates**, or visit [GitHub Releases](https://github.com/mogeldev/SCDA-XBERecomp-android/releases).
2. Download the new APK. Testing versions are prereleases; they are not stable releases.
3. Install it **over the existing app**, using the same signing certificate.
4. Open the app and choose **Play**. An ordinary APK update does not require reimporting or recompiling a working installation.

From 0.3.0-testing.1 the launcher checks GitHub quietly at each fresh app start and shows a notice **only when a newer release exists**; no message appears when you are up to date or offline. The check does not download or install anything automatically and includes prereleases.

**Never uninstall or clear app data to bypass an update problem.** That deletes saves/settings. If Android reports a signing mismatch, obtain a compatible APK instead. Published certificate SHA-256:

`1be501578a55867ac0b1fc488d516d33c07d14cfab2b43a69b8ace81e9cb8233`

The Windows builder is retired from 0.3.0-testing.1: builder ZIPs are refused for new imports; import the game itself instead. Existing installed games are not affected by an app update.

## Notices and corresponding source

**Licenses** displays packaged text, not mockup placeholders. Release downloads include a corresponding-source bundle covering the distributed toolchain materials and the additional pinned Turnip/loader sources.

Turnip binary provenance is based on upstream release metadata and its embedded Mesa revision; it has not been independently rebuilt byte-for-byte. [Technical provenance record](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/tools/turnip/SOURCES.md).

[Next: Controls](Controls) · [Troubleshooting](Troubleshooting)
