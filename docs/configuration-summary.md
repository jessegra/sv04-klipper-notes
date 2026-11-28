# Configuration summary: this SV04, as it ended up

*Last updated: 2026-11-27. A one-page record of the finished setup. Companion to `install-guide.md`, `troubleshooting.md`, `profiles.md`, and `klipper-config.md`, which hold the full steps and reasoning.*

This page collects in one place every setting, value, and decision from the Marlin-to-Klipper conversion, so you can see the whole configuration at a glance. It adds no new claims. Each item keeps the status label from the guide it came from:

- **Confirmed**: worked on this machine.
- **Suggested**: recommended, but no result was recorded.
- **Untested**: documented, not run.
- **Unresolved**: the cause was never isolated.

> **These values belong to one machine.** Offsets, PID results, `rotation_distance`, and Z limits depend on the individual printer. Use them as examples of the method, not numbers to copy.

## 1. The machine

| Item | This machine |
|---|---|
| Printer | Sovol SV04 (IDEX) |
| Mainboard | Creality V5.2.x-style board, **GigaDevice (GD)** MCU |
| Mainboard firmware | Prebuilt `firmware.bin` from the upstream Bully85 release, flashed from SD card |
| Probe | Stock Creality-branded BLTouch clone, on the left carriage (T0) |
| Hardware changes | Replacement Y endstop bracket that adds a few millimeters of Y travel (optional) |
| Touchscreen | Original screen kept, so the `SV04-with-display` config folder was used |
| Host | Raspberry Pi 4, USB data cable to the mainboard |

## 2. Software stack

| Component | Version or source |
|---|---|
| Pi OS | Mainsail OS via Raspberry Pi Imager. 64-bit Debian 13 "trixie", kernel 6.12.x, Python 3.13 |
| Klipper | Bully85 fork (`https://github.com/Bully85/klipper`, branch `master`), v0.12.0-0-g1c8f683a, shows "dirty" |
| Moonraker | v0.10.0-19 |
| Mainsail | v2.17.0 |
| Installer | KIAUH |
| Printer config | Bully85/Sovol-SV04-Klipper, `config/SV04-with-display` |
| Slicer | OrcaSlicer 2.5.1 |
| Windows tools | PuTTY (SSH), WinSCP (file transfer) |

## 3. Install path, in the order it happened

| Step | What was done | Status |
|---|---|---|
| Pi image | Flashed Mainsail OS. Set hostname, user, Wi-Fi, and SSH in Imager. Reserved the Pi's IP in the router. | Confirmed |
| Custom repo | Added the fork through KIAUH's **Settings, Switch Klipper source repository, A) Add repository**, then picked it by number. The old `klipper_repos.txt.example` method no longer applies. | Confirmed |
| apt failure | Ran `sudo apt-get update --allow-releaseinfo-change` after "Updating system package list failed". The install then continued. | Confirmed that it continued. Not proven necessary. |
| Python 3.13 build failure | Changed `cffi==1.14.6` to `cffi>=1.17.1` and `greenlet==2.0.2` to `greenlet>=3.1.1` in `~/klipper/scripts/klippy-requirements.txt`, then ran pip in `~/klippy-env` by hand. | Confirmed |
| Mainboard flash | Upstream `firmware.bin` alone on a FAT32 SD card (4096-byte allocation unit, 8 GB or smaller). Touchscreen cable unplugged during the flash. | Confirmed on GD |
| Config | Copied `SV04-with-display` into `~/printer_data/config/`, then uncommented the **GD** section in `printer.cfg`. | Confirmed |
| Moonraker `-g` flag | Upstream fix for the "invalid" Update Manager entry. | Not verified here |
| First start | Checked that `/dev/serial/by-id/` matches the `serial:` line under `[mcu]` (USB-serial vendor `1a86`). | Confirmed |

**Update policy:** don't update or "recover" Klipper from Mainsail's Update Manager. The host must keep matching the prebuilt `firmware.bin`, and a recover would undo the requirements edit. *(Precaution, not tested.)*

## 4. Klipper settings changed or confirmed

### Probe (`[bltouch]`)

| Setting | Value | Notes | Status |
|---|---|---|---|
| `x_offset` / `y_offset` | `0` / `25` | Probe position relative to the T0 nozzle | Confirmed |
| `z_offset` | From `PROBE_CALIBRATE` | Stored in the SAVE_CONFIG block | Confirmed |
| `stow_on_each_sample` | `False` | Pin stays down between samples | Confirmed |
| `probe_with_touch_mode` | `True` | **Added.** Fixed "BLTouch failed to deploy" after two to four mesh points | Confirmed |
| `samples` | `2` | | Confirmed |
| `speed` | `10` | Klipper's default is 5. Lowering it is a possible first step if failures return | Suggested |
| `pin_up_*` overrides | Left at defaults | Not needed | Confirmed |

### Extruders (`[extruder]` = T0, `[extruder1]` = T1)

| Setting | T0 | T1 | Status |
|---|---|---|---|
| `rotation_distance` | `7.373` (from `7.680`, 96 mm measured of 100 requested) | `7.373`, matched to T0 | T0 Confirmed. T1 not measured separately, but T1 test cubes measured fine |
| PID (at 205 °C) | About Kp 26.8, Ki 1.65, Kd 108, saved by `SAVE_CONFIG` | Left near upstream (about 24.7, 1.36, 112) | T0 Confirmed. T1 not re-tuned |
| `pressure_advance` | `0.08` | `0.08` | Testing value, not tuned. Set in Klipper only |
| `max_extrude_only_distance` | `100` | | Confirmed |
| `min_extrude_temp` | Recommended in both | Recommended in both | Suggested, not tested |

### Dual carriage and motion

| Setting | Value | Notes | Status |
|---|---|---|---|
| `DC_VARS` `variable_bed_x_max` | `302` | Sets the default copy spacing (151 mm) and the mirror axis (X = 151) | Confirmed |
| T1 XY offset | Set with `XY_offset_dual`, stored in the `[save_variables]` file | Heads aligned with a test print. Values are machine-specific | Confirmed |
| T1 Z offset | `variable_offset_z` in `DC_VARS` | Tuned live with `SET_GCODE_VARIABLE`, then written into the config | Confirmed (method) |
| `\|default(0)` on the T1 offset reads | Not added | Would stop `T1` erroring if the saved-variables file is reset | Suggested |
| Z `position_max` | `400` | Owner verified as reachable. Method not recorded | Confirmed |
| Y endstop | Moved with the new bracket | Re-measure Y=0, re-mesh, and recheck the prime line after moving it | Confirmed (change made) |
| `square_corner_velocity` | Default (5) | | Confirmed |
| Input shaper | Not configured | Approach for per-carriage X and shared Y is documented in `klipper-config.md` | Untested |

## 5. OrcaSlicer setup

### Presets

| Preset | Extruders | Mode line after `G28` | Heaters | Bed width | Status |
|---|---|---|---|---|---|
| Single T0 | 1 | `M605 S1`, `T0` | T0 | Full | Confirmed |
| Single T1 | 1 | `M605 S1`, `T1` | T1 | Right-hand reach. Prime at `X298` / `X297.7` | Confirmed by owner |
| Dual | 2 | `M605 S1`, `T0` | Both | Full | Confirmed (alignment test) |
| Copy | 1 | `M605 S1`, `T0`, `M605 S2` | Both | About 145 mm | Confirmed |
| Mirror | 1 | `M605 S1`, `T0`, `M605 S3` | Both | About half | Confirmed |

The full start and end G-code for each preset is in `profiles.md`.

### Settings on every preset

| Setting | Value |
|---|---|
| Extruder offsets | `0`, `0` on both extruder tabs. Klipper applies the T1 offset |
| IDEX/IQEX Printer option | Off. Final state not recorded, so check it |
| Change filament G-code | Empty (the stock `M600` caused an unload and pause) |
| Pause G-code | Empty |
| Pressure advance | Off in Orca. Klipper handles it |
| Retraction | `1.25 mm` at `40 mm/s` |
| Z-hop | `0.4 mm` |
| Acceleration / jerk | 500 mm/s² X and Y, jerk 8. Diagnostic values, not tuned limits |
| Bed mesh | Not in the start G-code for now |
| Orca's IDEX Modes grid | Not used. It emits G-code before `G28` |

### Start and end G-code decisions

- Both heaters are set explicitly with `M104 T0`/`T1` and `M109 T0`/`T1`. A plain `M104 S...` only heats the active head. *(Confirmed.)*
- End G-code turns off both nozzles and the bed, retracts 2 mm, runs the part fans for a 5 s dwell, lifts 100 mm above the print capped at `<SAFE_Z>`, runs `_PARK_TOOL`, turns the fans off, and moves the bed to `Y5`. *(The lift is Confirmed. The stringing fix and `Y5` direction are Suggested.)*
- `<SAFE_Z>` is a placeholder to fill with a verified height. The stock `printable_height - 10` lift drove the gantry to about 390 mm.

## 6. Problems hit and what fixed them

| Problem | Fix | Status |
|---|---|---|
| KIAUH `klipper_repos.txt.example` empty and unsavable | Use the KIAUH "Add repository" menu | Confirmed |
| "Invalid option" when typing the repo name | Pick the entry by number | Confirmed |
| "Updating system package list failed" | `apt-get update --allow-releaseinfo-change` | Confirmed (install continued) |
| `cffi` / `greenlet` wheels fail on Python 3.13 | Raise the pins | Confirmed |
| Long filament eject and pause after the prime line | Empty Orca's Change filament G-code (`M600`) | Confirmed |
| Second head not heating, grinding filament | Add `T1` heating lines | Confirmed |
| BLTouch fails to deploy mid-mesh | `probe_with_touch_mode: True` | Confirmed |
| Gantry rises to the top of Z after a print | Capped lift in end G-code | Confirmed |
| Pi lost Wi-Fi (127.0.1.1) | Reconnected with `sudo nmtui` | Confirmed. Cause unknown |
| Wrinkled walls on T0 only | Several changes made together, no single cause found | Unresolved |
| Under-extrusion on the resonance tower | Likely the hotend's melt limit | Unresolved |
| Stringing | Calibration order documented | Unresolved |

Details for each are in `troubleshooting.md`.

## 7. Still open

- Input shaper tuning: no measurements yet, and per-carriage support on the v0.12.0 fork is unconfirmed.
- T1 `rotation_distance`, PID, and pressure advance were not tuned separately.
- Pressure advance on both heads is still a testing value.
- The `<SAFE_Z>` value in the end G-code needs filling in.
- The final state of Orca's IDEX/IQEX option was not recorded.
- The bed mesh is not loaded at print start.
- `min_extrude_temp` and the `|default(0)` change are recommended but not applied.
- The wrinkled-wall, under-extrusion, and stringing issues have no confirmed cause.

## 8. What to back up

- `~/printer_data/config/`, including `printer.cfg`, `IDEX_mode.cfg`, and the SAVE_CONFIG block (PID, probe `z_offset`, meshes).
- The `[save_variables]` file, which holds the T1 XY offsets. Without it `T1` errors until `XY_offset_dual` is run again.
- The Orca presets (**File, Export, Export Preset Bundle**).
- The edited `klippy-requirements.txt` pins, so you can redo them if KIAUH re-clones the repository.

Don't publish the SAVE_CONFIG block, dated `printer-*.cfg` backups, `moonraker.conf`, logs, or exported Orca bundles without checking them first. See `klipper-config.md`, section 7.
