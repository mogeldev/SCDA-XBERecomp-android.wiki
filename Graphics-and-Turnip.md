# Graphics and Turnip

[Home](Home) → Graphics and Turnip

## Start with the manufacturer driver

The manufacturer Vulkan driver is the default. Start around **50% render resolution** if performance is low, then adjust for your device. Compare changes in the same gameplay scene with the same camera, vision mode and resolution. Do not judge campaign performance solely by a title screen.

The in-game **Recomp Settings → PERFORMANCE** page also contains presentation scaling and glow/effect quality controls. Faster options can affect rendering; change one setting at a time and check the picture. Menu labels describe the relevant trade-offs.

## Anti-aliasing and texture filtering

From 0.3.0-testing.1, **Recomp Settings → GRAPHICS** offers:

| Setting | Options | Default |
|---|---|---|
| **ANTI-ALIASING** | OFF · FXAA (FAST) · SMAA | SMAA |
| **ANISOTROPIC FILTERING** | OFF · 2x · 4x · 8x · 16x | 4x |

Anti-aliasing smooths the finished frame (HUD included) at render resolution, before it is scaled to the screen. At low render resolutions the effect is weaker and the picture slightly softer; FXAA is the cheaper choice. On Adreno 710 both had barely any performance impact in user testing. Switching applies immediately; the first switch may stutter once while shaders compile.

New defaults apply only to new or reset settings. Saved choices are kept on update; change them in the menu or use **Restore defaults**.

## Optional Turnip (0.2.0-testing.1+)

The APK includes the unmodified ARM64 **universal v4.5** driver from [Vauzi-17/710](https://github.com/Vauzi-17/710/releases/tag/4.5), not its SW or WIN variants. No root is required; it affects only this app, not the system driver.

### Which devices get the option?

The app reads the Adreno chip ID through Qualcomm's KGSL interface and matches it against the **exact bundled Mesa revision's A6xx–A8xx device table**. The driver and loader require ARM64.

- Supported matches see the option in the launcher and in-game PERFORMANCE menu.
- Unknown GPUs, older unsupported Adreno GPUs, Mali and x86_64 retain the manufacturer path.
- If Turnip is still selected but detection no longer succeeds, recovery selection remains visible and the game uses the manufacturer path.
- Detection does **not** automatically enable Turnip.

Source-listed support is not proof of successful gameplay on every firmware or chip. **Only Adreno 710 has physical validation for this integration.**

### Switch drivers

1. In the launcher choose **Vulkan driver**, or use **Recomp Settings → PERFORMANCE → VULKAN DRIVER**.
2. Select **Turnip v4.5 (experimental)** or **Manufacturer**.
3. **Completely close/force-stop the app, then reopen it.** Returning to the launcher alone is not a full restart. A live Vulkan instance is never switched.
4. Launch the same scene to compare. Turnip may need to warm its own shader/pipeline caches first.

The selection is saved separately from game settings so recovery remains possible without starting the game. Manufacturer and Turnip caches are separated; switching does not delete the old caches. No automatic driver updater or forced GPU-clock setting is added.

### If Turnip fails

Fully stop the app, reopen the launcher, select **Manufacturer**, then fully stop/reopen once more and choose Play. **Do not uninstall or clear app data.** If the custom loader cannot open, the app logs a manufacturer fallback. Later initialization failures or native driver crashes may require the manual recovery above.

Logs distinguish the requested loader from the verified driver. A line containing **`verified Turnip driver`** confirms actual Turnip activation; selecting it in a menu alone does not.

## Measured result

Redmi Note 13 Pro 5G / Adreno 710, same stationary starting-area scene, 60-second captures:

| Run | Mean of logged FPS samples | Sample range |
|---|---:|---:|
| Manufacturer, first | 62.4 | 61.0–63.7 |
| Turnip v4.5 | 69.3 | 68.2–70.4 |
| Manufacturer, repeat | 62.3 | 61.0–63.9 |

Approximately **11% higher sampled FPS for Turnip in this scene**. Six periodic samples per run, not continuous frame-time measurements or 1% lows. The phone warmed between runs; Android reported thermal status 0 at measurement boundaries, which does not rule out all clock variation. The user reported no visible issues during the initial test.

This is **not** a general speedup promise, campaign-wide test, visual-equivalence proof or long-term stability result.

[Next: Compatibility](Compatibility) · [Report a problem](Troubleshooting#report-a-bug)
