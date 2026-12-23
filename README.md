# Lilisuu

Lilisuu puts your own image on the Android back gesture. No root needed.

## Features

- Separate images for the left and right edges
- Icon size, swipe area, position and trigger distance controls
- Animations: Pop, Spin, Flip, Swing, Pulse and Slide
- Vibration feedback
- Disable in chosen apps
- One-time Shizuku setup to replace the stock back gesture
- Built-in music player

## Requirements

- Android 13 or later
- [Shizuku](https://shizuku.rikka.app/) (only to replace the stock back gesture)

## Installation

1. Download the APK from [Releases](../../releases/latest) and install it.
2. If Play Protect or Samsung Auto Blocker blocks it, only continue if you trust the source. Turn protection back on after installing.
3. Open Lilisuu, go to **Settings** and tap **Open Accessibility**. Turn on Lilisuu.
4. If it is greyed out, tap **Allow restricted settings**, then **⋮ → Allow restricted settings**, and try again.
5. Tap **Remove battery restriction**. On Samsung, add Lilisuu to **Never sleeping apps**. On MIUI, turn on **Autostart**.

## Shizuku setup (once)

1. Install Shizuku.
2. Turn on **Developer options** (tap **Build number** seven times; on MIUI, tap the MIUI version).
3. Connect to Wi-Fi and start Shizuku using **Wireless debugging**, following the steps in the app.
4. In Lilisuu, go to **Settings**, tap **Set up with Shizuku** and allow access.
5. When you see **Done!**, you can turn off Shizuku, Wireless debugging and Wi-Fi.

## Full-height swipe area

In **Back gesture**, set **Position from bottom** to 0 and raise **Swipe area height**. This covers the left and right edges only.

## Uninstalling

Use **Settings → Uninstall safely**. This restores the stock back gesture first.

If you already deleted the app and the back gesture is missing, run these in a Shizuku shell app such as aShell:

```
settings put secure back_gesture_inset_scale_left 1
settings put secure back_gesture_inset_scale_right 1
```

## Permissions

| Permission | Why |
|---|---|
| Accessibility | Detects edge swipes, goes back and draws your image |
| Write secure settings | Turns the stock back gesture off or on |
| Ignore battery optimisation | Keeps the service running |
| Run at startup | Switches the service back on after a restart |
| Request uninstall | Powers **Uninstall safely** |

## Limitations

- This draws over the system instead of modifying it.
- Some phones, especially with Samsung or Xiaomi software, may ignore or reset the gesture setting.

## Disclaimer

Use at your own risk.
