# Controls

[Home](Home) → Controls

Use an SDL-compatible controller or the on-screen touch controls. A controller is recommended, not required.

## Touch controls

The fixed layout follows Microsoft's thumb-arc guidance:

- **Left:** movement stick, d-pad, LT/LB and left-stick click (LS).
- **Right:** looking stick, A/B/X/Y, RT/RB and right-stick click (RS).
- **Top:** Back and Start.

Touch input acts as player 1's controller, so controller rebinding also applies. Looking uses the right stick, not a free-swipe area. Button presses provide short haptic feedback.

## Gyro aiming (0.1.0-testing.7 and newer)

Open **Recomp Settings → CONTROLLER → GYRO**. Enable **GYRO AIMING** (off by default) and select **GYRO SOURCE → PHONE** (Android default). Existing source selections are preserved.

Phone gyro requires both a gyroscope and accelerometer. It adds camera motion **only while aiming a weapon or using the sniper scope**, alongside touch/stick look. Controller gyro remains available through CONTROLLER source.

- Adjust **GYRO SENSITIVITY** and **GYRO AXIS** (YAW / ROLL / WORLD).
- **INVERT X AXIS / INVERT Y AXIS** here are independent of stick inversion. Older settings inherit the previous stick inversion to preserve gyro direction.
- Select **CALIBRATE GYRO**, then rest the phone still for about two seconds. The status refreshes to **DONE**, or **RETRY** after ten seconds without a valid still window.
- Phone mode does not use the controller-only activation/recenter buttons (shown as NONE). It works even with the touch overlay hidden.
- Focus loss/pause stops phone input and discards pending motion. Both landscape orientations are supported; broader device/sensor testing remains open.

## Touch settings

Open **Recomp Settings → CONTROLLER → GENERAL**:

| Setting | Options |
|---|---|
| TOUCH CONTROLS | **AUTOMATIC** (default): shown only while no controller is connected; **ON**: always shown; **OFF**: hidden |
| TOUCH CONTROLS OPACITY | 10–100%; default **50%** |

Connecting or disconnecting a controller updates automatic visibility within about a quarter second.

Positions and sizes are fixed; there is no layout editor. Triggers are fully pressed or released, not partially pressed. Touch controls can overlap the game HUD—adjust opacity if needed.

## Defaults and existing settings

Gyro aiming is off by default; PHONE is the Android default gyro source. Existing selections are retained on update. Skip intro movies defaults to ON for new/reset settings; saved preferences are not overwritten.

The launcher supports native touch and controller/keyboard focus navigation. In-game control settings are separate from launcher navigation.

[Next: Graphics and Turnip](Graphics-and-Turnip) · [Troubleshooting](Troubleshooting)
