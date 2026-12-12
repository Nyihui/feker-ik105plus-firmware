# Feker IK105 Plus — Custom Firmware `v0102-mod`

Modded firmware for the **Feker IK105 Plus** tri-mode mechanical keyboard, based on official stock firmware `CSD575-V0101-20231222`.

## What's Changed

### Fixed
- **Removed wakeup typing lockout:** You can type immediately when waking the keyboard from sleep instead of waiting ~1.5 seconds.
- **Removed wakeup/power-on white sweep animation:** Skips the slow 105-key white running-light sweep and restores your saved lighting right away.
- **Fixed lighting modes breaking after power-cycle:** Resolved a stock firmware bug where modes like **Stars**, **Static**, **Flowers**, **Wave**, **Scan**, **Stream**, **Surmount**, **Sine**, and **Speed** failed to initialize properly after turning the keyboard off and on (or after indicator blinks).
- **Fixed Factory Reset breaking wireless typing:** Resolved a critical stock firmware bug where Factory Reset (`Fn + Backspace` or via software) accidentally erased the wireless keystroke transmission code (`0x6C40..0x6C7F`), permanently breaking 2.4GHz and Bluetooth typing until reflashed. Factory Reset is now safe on both wired and wireless.
- **Fixed `Fn + Space` battery indicator gaps:** Fixed off-by-one thresholds at `90%`, `80%`, `70%`, `60%`, `50%`, `40%`, `30%`, `20%`, and `10%` so exact tens no longer drop down to 1 red key.

### Removed
- **Disabled Audio Visualizer / Live RGB Sync (`0x50`):** Prevents the keyboard backlight from ever getting stuck off if software disconnects mid-sync.

### Other
- **Firmware version bumped:** `0101` → `0102` (reported over USB and in the updater).
- **English-only updater UI:** Removed Chinese UI strings from the updater executable and cleaned up the window title and status messages.

## Compatibility
- Fully compatible with both the **official Feker IK105 Plus software** and the custom open-source configurator app.
- Tri-mode connectivity (Wired USB, 2.4GHz dongle, Bluetooth), Mac/Win physical switch, all 19 lighting effects, Custom Per-Key lighting, key remapping, macros, and `Fn` shortcuts all remain intact.

## How to Flash
1. Connect your Feker IK105 Plus via **USB cable** (switch set to **Wired USB** mode — flashing over the 2.4GHz dongle is not supported).
2. Run **`IK105-PLUS-v0102-mod.exe`** and click **Click to Update**.
3. Wait until it shows **`PASS: Firmware updated successfully.`** — do not unplug the USB cable while flashing.

> **Disclaimer:** Flashing modified firmware is at your own risk. Make sure your keyboard is a **Feker IK105 Plus** (`VID 320F / PID 5055`) before flashing. You can flash back to the official `CSD575-V0101-20231222` updater at any time over USB.
