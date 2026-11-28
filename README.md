# tented41 ZMK config

This builds firmware for both halves on GitHub Actions. Nothing needs installing on your computer.

## Getting it on the keyboard
1. **Make a GitHub repo.** Create an empty repo (public or private), put the contents of this folder in it, and push. The `.github/workflows/build.yml` file starts the build on every push.
2. **Download the firmware.** On GitHub, open **Actions → the latest run → Artifacts → firmware**. The zip contains three `.uf2` files: one with `tented41_left` in its name, one with `tented41_right`, and one with `settings_reset`.
3. **Flash each half:**
   - Plug the half in over USB and **double-tap the reset button** on the controller board. A drive called `NICENANO` appears.
   - First time only: copy the `settings_reset` file to it. Then double-tap reset again and copy that half's firmware.
   - Do the same for the other half.
4. **Pair.** Turn both halves on. The left half talks to the computer, so pair with **"Tented41"** in your Bluetooth settings. The right half connects to the left half on its own.

## Changing the layout
1. Edit the legends in the keycap legend editor and export the zip. It contains `legends.json`.
2. Replace `legends.json` here, then run `python3 gen_keymap.py legends.json`. This rewrites both keymap files.
3. Commit and push. GitHub builds new firmware.

A legend the script doesn't recognise stops it with a message. Add a binding for that legend to `BASE` in `gen_keymap.py`.

## Fn layer
Hold Fn, on either thumb:

| Key | With Fn |
|---|---|
| F1–F5 | Bluetooth device 1–5 |
| F6 | Forget the current device's pairing |
| Tab | Switch USB / Bluetooth output |
| F7 F8 F9 | Previous / play-pause / next |
| F10 F11 F12 | Mute / volume down / volume up |
| PgUp / PgDn / Caps | (nothing while the backlight is disabled; brighter / dimmer / on-off when enabled) |
| ← → | Home / End |
| ↑ ↓ | Page Up / Page Down |
| Backspace | Delete |
| Del (left thumb) | Insert |
| P | Print Screen |
| `~ (left) or =+ (right) | Bootloader for that half, for flashing without reaching the reset button |
| Esc (left) or -_ (right) | Restart that half |

## Settings (`config/tented41.conf`)
- Backlight is **disabled** in this version (LEDs not fitted). To turn it back on: set `CONFIG_ZMK_BACKLIGHT=y` (and uncomment the lines under it) in `config/tented41.conf`, set `BACKLIGHT = True` in `gen_keymap.py`, then run `python3 gen_keymap.py legends.json`.
- Sleep: the keyboard sleeps after 30 minutes idle, and any key wakes it. Change `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT` (in ms) to adjust.

## Notes
- The matrix is 7 rows × 7 columns per half, with col2row diodes. Column 0 is the outer pinky column on both halves, and the right half uses `col-offset = 7`. The thumb-key order was checked against the PCB nets.
- This config hasn't been compiled yet. If the first GitHub build fails, send the error log and it can be fixed.
