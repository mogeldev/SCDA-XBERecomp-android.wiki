# Troubleshooting

[Home](Home) → Troubleshooting

**Do not uninstall or clear app data to troubleshoot:** that deletes saves/settings. Never share game assets, XBE files, generated sources or compiled game libraries in a bug report.

## Installation fails

Check Android 10+, a 64-bit ARM64/x86_64 device and Vulkan 1.1. Android 10 is experimental. For an update signing mismatch, use an APK signed with the same certificate as your installed version; do not uninstall to bypass the mismatch.

## Unsupported game / builder-version error

Verify the [supported original-Xbox game and hashes](Setup). PC and Xbox 360 files do not work. A versioned prebuilt game ZIP must be created by the Windows builder matching your app version.

## No on-device compilation on x86_64

Expected only in 0.2.0-testing.2 and earlier: update to 0.2.0-testing.3 or newer, which compiles on x86_64 too. Alternatively use the matching Windows builder to create the dual-ABI game ZIP and import it; Android selects x86_64 automatically.

## Import or compilation stops

Keep setup open and allow room for input, extraction, campaign assets and compilation. The tested phone needed 6–8 minutes for compilation alone; slower devices may take longer. If interrupted, **Compile / resume** reuses verified compiler objects. Failed/cancelled extraction can require selecting the source again. Record the displayed error rather than deleting application data.

## “Game folder already exists”

Import deliberately refuses to overwrite an existing game installation. An ordinary APK update does not require reimporting. If replacing an existing dump is necessary, back up saves/settings first and ask for guidance rather than clearing app data.

## Performance or graphics problems

Start at **50% render resolution**. Other GPUs may behave differently from the [tested devices](Compatibility). The automatic Mali workaround is limited to one tested driver; it is not a general fix for every Mali GPU. Avoid assuming a title-screen check proves campaign stability.

## Turnip option missing

The option is offered only to ARM64 devices whose KGSL chip ID matches the bundled Mesa GPU table. Mali, x86_64, unknown chips and detection failures keep the manufacturer path. This is intentional; do not try installing a random driver ZIP. See [Graphics and Turnip](Graphics-and-Turnip).

## Game fails after selecting Turnip

Fully stop the app and reopen the launcher. Select **Vulkan driver → Manufacturer**, then fully stop and restart again. Do not uninstall or clear data. A full restart is required: changing the selection does not replace the driver already running in the game process.

If you suspect fallback, include startup logs showing the requested loader and actual driver. `verified Turnip driver` confirms Turnip rather than merely the saved selection.

## Gyro calibration or motion

Phone gyro requires both gyroscope and accelerometer, and only affects weapon aiming/sniping. Enable it under **CONTROLLER → GYRO**, choose PHONE and calibrate while the phone rests still for about two seconds. Expect DONE or RETRY after at most ten seconds; try again on a stable surface if necessary. X/Y inversion is independent of stick inversion. See [Controls](Controls).

## Launcher or license page

Long menus and notices scroll. Back returns from license text to the list, then to the launcher. Requirements and licenses are available without importing game content. If text overlaps or controls are inaccessible, report screen size, Android font size and a screenshot; do not reset game data.

## Report a bug

For compatibility results, the launcher's **Share device report** pre-fills device, Android and GPU/driver details. Review it before sending; nothing is sent automatically.

[Open a GitHub issue](https://github.com/mogeldev/SCDA-XBERecomp-android/issues) with:

- App version, device model, Android version and GPU/driver if known.
- Whether setup used on-device compilation or the Windows builder (include builder version).
- Steps to reproduce, level/location, expected result and actual result.
- Controller/touch/gyro input, render resolution and relevant settings.
- Manufacturer or Turnip selection, whether you fully restarted after switching, and the actual startup driver log if available.
- The exact error or a screenshot; logs if available. Remove personal information before sharing.

Please do not attach your game ZIP, `default.xbe`, game assets or `libscda_code.so`.
