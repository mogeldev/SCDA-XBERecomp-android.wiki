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

## Windows builder (retired)

The Windows builder is **retired from 0.3.0-testing.1** and is no longer published. Both ARM64 and x86_64 compile the game on the device. Game ZIPs from a versioned builder are refused for new imports; import the game ISO, archive or folder instead. Older builder downloads remain on their releases for reference only.

## After setup

The new landscape launcher shows **Play**, update checking, requirements and license notices. The Vulkan-driver row appears on eligible Adreno devices. See [Launcher and updates](Launcher-and-Updates) for navigation and [Graphics and Turnip](Graphics-and-Turnip) for driver selection.

## Updates and data

- The launcher offers **Play** and **Check for updates**. From 0.3.0-testing.1 the launcher also checks quietly at each start and only notifies you when a newer release (prereleases included) exists; tapping the button shows the result either way. Nothing is downloaded or installed automatically.
- **Install updates over the existing app with the matching signing certificate. Do not uninstall or clear app data:** that deletes saves/settings.
- A working installation does not need reimporting for every update.
- Existing game folders are not overwritten by import. See [Troubleshooting](Troubleshooting) if setup reports an error.

[Next: Launcher and updates](Launcher-and-Updates)
