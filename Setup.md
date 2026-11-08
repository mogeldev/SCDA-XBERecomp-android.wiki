# Setup

[Home](Home) → Setup

Current release: **[0.2.0-testing.3](https://github.com/mogeldev/SCDA-XBERecomp-android/releases/tag/v0.2.0-testing.3)** (prerelease).

## Requirements

- Android 10+, ARM64 or x86_64, Vulkan 1.1. **Android 10 is experimental.**
- Touch controls or an SDL-compatible controller.
- Roughly **3.5 GB for campaign assets**, plus the input copy, temporary extraction space and at least **512 MiB for compilation**. Prebuilt ZIP imports need room for both the ZIP and extracted game.
- Your own legally acquired, supported **original-Xbox** game. PC and Xbox 360 game files do not work.

## Supported game

Redump-verified **Tom Clancy's Splinter Cell - Double Agent (USA, Europe) (En,Fr,De,Es,It)**:

| Input | Checksum |
|---|---|
| Redump ISO CRC-32 | `DF53C218` |
| Redump ISO MD5 | `06161188422B4D2EAB54D30F3158E0AA` |
| Redump ISO SHA-1 | `83D68B38A8514B6D2580EA0F57487CD575EDD4B7` |
| Extracted `default.xbe` SHA-1 | `91290baf93c2f6ae735a3106c48734665c826d84` |

A compatible XISO made from this disc also works. For an extracted folder, provide `default.xbe`, `Default/` and `Media/`. Other game builds are unsupported. These are verification hashes, not download links.

## Compile on your device

1. Install `scda-debug.apk` from the [releases page](https://github.com/mogeldev/SCDA-XBERecomp-android/releases) and open SCDA. The APK includes ARM64 and x86_64 runtimes and compiler tools; on-device compilation works on both from 0.2.0-testing.3 (earlier releases: ARM64 only).
2. Import **ISO/XISO, ZIP, 7z, RAR or TAR**, or select an extracted game folder. Archives may contain one ISO or one game folder. Encrypted/split archives and CHD/CSO/CCI are unsupported.
3. Keep setup open. Compilation took about **6–8 minutes on the tested Adreno 710 phone**, excluding import time; other devices may take longer. On an x86_64 emulator it took about 5 minutes. Back cancels; **Compile / resume** retains verified compiler work.
4. After successful setup, the game launches. Start with **50% render resolution** and use [touch controls or a controller](Controls).

## Windows builder: one ZIP for ARM64 and x86_64

Optional on ARM64 and x86_64 from 0.2.0-testing.3. In 0.2.0-testing.2 and earlier, it is required on x86_64, where on-device compilation is ARM64-only.

1. Download `SCDA-Android-<version>-Windows-Builder.zip` with the **same version as the app**. The builder runs on Windows 10/11 x64.
2. Extract the complete package into a writable folder and run `SCDA-Android-Builder.exe`. Keep the companion scripts, `compiler/` and `licenses/` folders together.
3. Select an extracted game folder with **Folder...**, or an original Xbox ISO/XISO with **ISO...**. The source image is not modified.
4. Choose an output outside the source folder with **Save as...**, then **Build game ZIP**. Both architectures are compiled; completed objects are reused on retry.
5. Copy the resulting ZIP to Android, open SCDA and import it. The app selects the correct architecture automatically.

No SDK or compiler installation is required on the player's Windows PC. See the [builder documentation](https://github.com/mogeldev/SCDA-XBERecomp-android/blob/main/tools/android-builder/README.md) for storage, retry and packaging details.

**Keep the resulting game ZIP private.** It contains your game and compiled game code, neither of which may be redistributed as part of this project.

## After setup

The new landscape launcher shows **Play**, update checking, requirements and license notices. The Vulkan-driver row appears on eligible Adreno devices. See [Launcher and updates](Launcher-and-Updates) for navigation and [Graphics and Turnip](Graphics-and-Turnip) for driver selection.

## Updates and data

- The launcher offers **Play** and **Check for updates**. Update checking contacts GitHub only when tapped and opens the newest release page, including prereleases. Nothing is downloaded or installed automatically. The Windows builder has the same check.
- **Install updates over the existing app with the matching signing certificate. Do not uninstall or clear app data:** that deletes saves/settings.
- A working installation does not need reimporting for every update. For a new prebuilt import, use the builder matching the app version; other versioned ZIPs are refused.
- Existing game folders are not overwritten by import. See [Troubleshooting](Troubleshooting) if setup reports an error.

[Next: Launcher and updates](Launcher-and-Updates)
