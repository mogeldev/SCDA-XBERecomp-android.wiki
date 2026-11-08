# Troubleshooting

**Do not uninstall or clear app data to troubleshoot:** that deletes saves/settings. Never share game assets, XBE files, generated sources or compiled game libraries in a bug report.

## Installation fails

Check Android 10+, a 64-bit ARM64/x86_64 device and Vulkan 1.1. Android 10 is experimental. For an update signing mismatch, use an APK signed with the same certificate as your installed version; do not uninstall to bypass the mismatch.

## Unsupported game / builder-version error

Verify the [supported original-Xbox game and hashes](Setup). PC and Xbox 360 files do not work. A versioned prebuilt game ZIP must be created by the Windows builder matching your app version.

## No on-device compilation on x86_64

This is expected. Use the matching Windows builder to create the dual-ABI game ZIP, then import that ZIP. Android selects x86_64 automatically.

## Import or compilation stops

Keep setup open and allow room for input, extraction, campaign assets and compilation. The tested phone needed 6–8 minutes for compilation alone; slower devices may take longer. If interrupted, **Compile / resume** reuses verified compiler objects. Failed/cancelled extraction can require selecting the source again. Record the displayed error rather than deleting application data.

## “Game folder already exists”

Import deliberately refuses to overwrite an existing game installation. An ordinary APK update does not require reimporting. If replacing an existing dump is necessary, back up saves/settings first and ask for guidance rather than clearing app data.

## Performance or graphics problems

Start at **50% render resolution**. Other GPUs may behave differently from the [tested devices](Compatibility). The automatic Mali workaround is limited to one tested driver; it is not a general fix for every Mali GPU. Avoid assuming a title-screen check proves campaign stability.

## Report a bug

[Open a GitHub issue](https://github.com/mogeldev/SCDA-XBERecomp-android/issues) with:

- App version, device model, Android version and GPU/driver if known.
- Whether setup used on-device compilation or the Windows builder (include builder version).
- Steps to reproduce, level/location, expected result and actual result.
- Controller or touch input, render resolution and relevant settings.
- The exact error or a screenshot; logs if available. Remove personal information before sharing.

Please do not attach your game ZIP, `default.xbe`, game assets or `libscda_code.so`.
