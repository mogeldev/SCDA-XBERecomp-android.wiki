# Setup

## Requirements

- **Android 10+**, ARM64 or x86_64, **Vulkan 1.1**. Android 10 is experimental.
- Your own supported **original-Xbox** game; not PC or Xbox 360.
- About **3.5 GB for campaign assets**, plus input copy/extraction space and at least **512 MiB for compilation**.
- Controller recommended; touch controls available. See [tested devices](Compatibility).

## Supported game

Redump-verified **Tom Clancy's Splinter Cell - Double Agent (USA, Europe) (En,Fr,De,Es,It)**:

| Input | Checksum |
|---|---|
| Redump ISO CRC-32 | `DF53C218` |
| Redump ISO MD5 | `06161188422B4D2EAB54D30F3158E0AA` |
| Redump ISO SHA-1 | `83D68B38A8514B6D2580EA0F57487CD575EDD4B7` |
| Extracted `default.xbe` SHA-1 | `91290baf93c2f6ae735a3106c48734665c826d84` |

A compatible XISO made from this disc also works. Other game builds are unsupported. These are verification hashes, not download links.

## Compile on your device

1. Install `scda-debug.apk` from [Releases](https://github.com/mogeldev/SCDA-XBERecomp-android/releases) and open SCDA. One APK includes both architectures and compiler tools.
2. Select **Import game file** or **Extracted folder**.
3. Keep setup open through import and compilation. Tested compilation times: **6–8 minutes on Adreno 710**, about **5 minutes on an x86_64 emulator**, excluding import. Other devices vary.
4. The game starts automatically. Start around **50% render resolution**; adjust in [graphics settings](Graphics-and-Turnip).

| Input | Contents / limits |
|---|---|
| ISO / XISO | Supported original-Xbox disc image |
| ZIP, 7z, RAR, TAR | One game folder or one ISO; no encrypted or split archives |
| Extracted folder | `default.xbe`, `Default/` and `Media/` |
| CHD / CSO / CCI | Unsupported |

**Back** requests cancellation. **Compile / resume** reuses verified compiler work. Interrupted extraction may need the input selected again. Import does not overwrite an existing game folder.

## Windows builder (retired)

No Windows builder is published from 0.3.0-testing.1 onward. Import the game itself and compile on Android. Versioned ZIPs from older builders fail the app-version check; older unversioned ZIP support remains for compatibility. Already installed games are unaffected.

## Updating

Install the new APK **over the existing app with the same signing certificate**. No reimport is needed for an ordinary update. **Do not uninstall or clear app data:** saves/settings would be deleted.

[Launcher, updates and diagnostics](Launcher-and-Updates) · [Import problems](Troubleshooting)
