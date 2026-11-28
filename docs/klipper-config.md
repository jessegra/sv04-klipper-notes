# Klipper configuration notes for the SV04 (IDEX)

*Last updated: 2026-11-24. Companion to `install-guide.md`, `troubleshooting.md`, and `profiles.md`.*

These notes cover the parts of the Klipper config we touched: the BLTouch, the two extruders, the input shaper approach for two carriages, and where things live. They are not a full config. The base configuration comes from the upstream SV04 repository.

Status labels: **Confirmed** (worked on our machine), **Suggested** (we recommended it but didn't record a result), **Untested** (documented, not run by us).

> **Pins, offsets, PID values, and calibration numbers are specific to one machine.** Treat any number here as an example of the method, not a value to copy.

## 1. Where things live

Mainsail's config editor shows the files. Over SSH:

```
ls ~/printer_data/config/
grep -n -E "^\[(printer|stepper_|dual_carriage|extruder|bltouch|bed_mesh|input_shaper|save_variables|include)" ~/printer_data/config/printer.cfg
grep -n -A3 "\[save_variables\]" ~/printer_data/config/*.cfg
sed -n '/SAVE_CONFIG/,$p' ~/printer_data/config/printer.cfg
```

Things to know:

- **The `#*# <--- SAVE_CONFIG --->` block** at the bottom of `printer.cfg` is written by Klipper when you run `SAVE_CONFIG`. It holds saved values such as PID results, the probe `z_offset`, and bed meshes. Edit your own settings **above** that line. Values in the block override the same keys above it, and Klipper comments out the original lines when it saves a new value (this is why a PID tune makes the old `pid_` lines in the main section appear commented out).
- **Dated backups** such as `printer-YYYYMMDD_HHMMSS.cfg` are created by Klipper on each `SAVE_CONFIG`. Exclude them from searches (`--exclude='printer-20*.cfg'`), and don't publish them.
- **The saved-variables file** named by `[save_variables]` holds the dual-carriage XY offsets. Back it up with your config.
- **The IDEX macros and fan definitions** live in a separate file (ours is `IDEX_mode.cfg`). Check which files `printer.cfg` includes with `grep -n "^\[include" ~/printer_data/config/printer.cfg`. See `profiles.md`.

## 2. BLTouch

Our `[bltouch]` section, with the fix that solved intermittent failures during bed mesh calibration:

```
[bltouch]
sensor_pin: ^PD12        # board-specific, use the pins from your own config
control_pin: PD13        # board-specific
x_offset: 0
y_offset: 25
#z_offset: 0             # saved by PROBE_CALIBRATE into the SAVE_CONFIG block
speed: 10
stow_on_each_sample: False
samples: 2
probe_with_touch_mode: True   # added to fix "BLTouch failed to deploy"
```

**Confirmed:** with `stow_on_each_sample: False` the pin stays down between samples. Without `probe_with_touch_mode: True`, the mesh run probed two to four points, the probe blinked red, and the next point failed with "BLTouch failed to deploy". Homing worked, because it is a single deploy, probe, and stow. Klipper's BL-Touch documentation recommends touch mode with this setting.

Notes:

- **Offsets:** `x_offset` and `y_offset` are the probe's position relative to the nozzle. `z_offset` comes from `PROBE_CALIBRATE`. **Re-run `PROBE_CALIBRATE` after changing the nozzle or probe mount.** *(Suggested.)*
- **Which carriage holds the probe:** the left carriage (T0). On our machine it is the stock Creality-branded BLTouch clone that the SV04 ships with. Probing must be done with T0 active, and the second head's Z offset is handled separately (see `profiles.md`).
- **Clearance:** with `stow_on_each_sample: False`, the toolhead makes horizontal moves with the pin down. Make sure the pin clears the bed and clips at your `horizontal_move_z`.
- **If the probe blinks red,** run `BLTOUCH_DEBUG COMMAND=reset`.
- **Pin test** (head high, nothing touching the pin): `BLTOUCH_DEBUG COMMAND=pin_down`, `BLTOUCH_DEBUG COMMAND=touch_mode`, `QUERY_PROBE` should report open, push the pin up gently and it should report TRIGGERED, then `BLTOUCH_DEBUG COMMAND=pin_up`.
- **Do not set `pin_up_reports_not_triggered` or `pin_up_touch_mode_reports_triggered` to False on a genuine BLTouch** unless the pin test calls for it. Klipper's documentation warns this can increase probing time and the risk of damage. We did not need to change either.
- **Speed:** Klipper's default is 5. We ran 10. Lowering it is a reasonable first step if you see intermittent failures. *(Suggested.)*

## 3. Extruders

Both extruders are named `extruder` (T0) and `extruder1` (T1). Each has its own `rotation_distance`, PID, and pressure advance.

### rotation_distance

The upstream default was `7.680` on both. We calibrated T0 as follows. **Confirmed** (method):

1. Heat the nozzle, mark the filament 120 mm above the extruder entry, run `M83` then `G1 E100 F60`.
2. Measure how much filament moved. We measured 96 mm of the requested 100.
3. New value = old × (actual ÷ requested) = `7.680 × 0.96 = 7.373`.
4. Edit `[extruder]` above the SAVE_CONFIG block, run `RESTART`, and repeat the test.

T1 uses the same `rotation_distance` as T0. We did not run a separate extrusion test on T1, but test cubes printed from T1 measured fine. If you see over- or under-extrusion on the second head, run the same test on it.

If Klipper rejects the 100 mm test with an "extrude only move too long" error, check `max_extrude_only_distance` (ours is `100`) and use 90 mm in the formula.

### PID

```
PID_CALIBRATE HEATER=extruder TARGET=205
SAVE_CONFIG
PID_CALIBRATE HEATER=extruder1 TARGET=205
SAVE_CONFIG
```

Use your normal print temperature. `SAVE_CONFIG` restarts Klipper, so run it with the printer idle. As a sanity range only, our T0 result was about Kp 26.8, Ki 1.65, Kd 108, near the upstream T1 values (about 24.7, 1.36, 112). Don't copy these.

### Pressure advance

Set it per extruder in the main section (`pressure_advance:` under `[extruder]` and `[extruder1]`), above the SAVE_CONFIG block. To test without editing the file, run `SET_PRESSURE_ADVANCE ADVANCE=<value>` (or add `EXTRUDER=extruder1`). A console setting lasts until restart. `SET_PRESSURE_ADVANCE` with no parameters shows the active values. We used `0.08` on both heads while testing, which is **not a recommendation**. Tune with Klipper's pressure advance test. **Keep it in Klipper only**, with Orca's pressure advance option off.

### Cold extrusion guard

Setting `min_extrude_temp` in both extruder sections makes Klipper stop with an error instead of grinding filament into a cold nozzle. *(Suggested, not tested.)*

## 4. Dual carriage settings

The dual-carriage behavior, `DC_VARS`, and the XY and Z offset procedure are covered in `profiles.md`. Two reminders from our setup:

- `variable_bed_x_max` in `DC_VARS` (ours is `302`) sets the default copy spacing and the mirror axis.
- `T1` reads `dual_x_offset` and `dual_y_offset` from the saved-variables file without a fallback value. If that file is reset, `T1` errors until `XY_offset_dual` is run again. Adding `|default(0)` to those two lines would avoid it. *(Suggested.)*

## 5. Input shaper for two carriages (Untested)

We did not finish input shaper tuning, so we have no measured frequencies to publish. Resonance depends on each machine's frame, belts, and carriages, so measure your own values instead of copying anyone else's. This section records the approach from Klipper's Resonance Compensation documentation, adapted to this printer.

**Version caveat.** The upstream fork reports Klipper v0.12.0. The online documentation describes the latest Klipper, so some commands or options may not exist in your version. For example, the docs tell you to run `SET_VELOCITY_LIMIT MINIMUM_CRUISE_RATIO=0`. If Klipper says it's unknown, an older setting called `ACCEL_TO_DECEL` (or `max_accel_to_decel`) may apply instead. Also confirm that your version supports per-carriage shapers by running `SET_INPUT_SHAPER` after you add the section. *(Unverified.)*

**Approach:**

1. Fix mechanical causes first: belt tension, loose pulleys, play in carriages or bed.
2. Slice Klipper's ringing tower (`docs/prints/ringing_tower.stl` in the Klipper repository) in a Single T0 preset with a high outer-wall speed (80 to 100 mm/s), minimal walls, no infill, and Orca's accelerations and pressure advance disabled so they don't override the test. Run `TUNING_TOWER COMMAND=SET_VELOCITY_LIMIT PARAMETER=ACCEL START=1500 STEP_DELTA=500 STEP_HEIGHT=5` before the print.
3. Measure the ringing on the X and Y marks, then frequency = speed × oscillations ÷ distance.
4. **Measure X separately for each carriage** (a Single T1 preset for T1). **Y is shared**, so measure it once and use the same Y shaper for both.
5. Configure both carriages with an empty `[input_shaper]` plus a delayed G-code, as in Klipper's documentation:

   ```
   [input_shaper]
   # Intentionally empty

   [delayed_gcode init_shaper]
   initial_duration: 0.1
   gcode:
     SET_DUAL_CARRIAGE CARRIAGE=1
     SET_INPUT_SHAPER SHAPER_TYPE_X=<t1_shaper> SHAPER_FREQ_X=<t1_freq> SHAPER_TYPE_Y=<y_shaper> SHAPER_FREQ_Y=<y_freq>
     SET_DUAL_CARRIAGE CARRIAGE=0
     SET_INPUT_SHAPER SHAPER_TYPE_X=<t0_shaper> SHAPER_FREQ_X=<t0_freq> SHAPER_TYPE_Y=<y_shaper> SHAPER_FREQ_Y=<y_freq>
   ```

   The shaper settings persist across later `SET_DUAL_CARRIAGE` changes, so the `T0` and `T1` macros need no changes. Keep the Y values identical in both lines.
6. Choose between MZV and EI by printing the tower with each, then set `max_accel` to the lower of the acceleration where ringing is acceptable and the one where smoothing starts. Leave `square_corner_velocity` at its default of 5.
7. **Bed slinger note:** the Y frequency drops as more filament sits on the bed, so large parts may ring differently from the test. EI tolerates that better than MZV, at the cost of more smoothing.
8. Re-tune pressure advance afterward.

Our Orca motion settings during testing (500 mm/s² X and Y acceleration, jerk 8) were deliberately low diagnostic values, not tuned limits.

**Accelerometer option:** an ADXL345 wired to the Pi's SPI pins lets Klipper's resonance measurement tools automate this, one carriage at a time. We did not set one up. *(Untested.)*

## 6. Motion limits and the Y endstop

- `square_corner_velocity` is in `[printer]`. If the line is absent, Klipper uses 5. `SET_VELOCITY_LIMIT` with no parameters reports the active limits.
- We moved the Y endstop with a **new bracket** to gain a few millimeters of Y travel, which works only if the axis physically has room. After moving an endstop, re-measure where Y=0 sits, redo the bed mesh, recheck the prime line, and update `position_endstop` if the trigger point moved.
- `position_min` and `position_max` are software limits that do not add physical travel. Test travel by jogging in small steps before trusting a new limit. Our Z `position_max` is 400, which the machine's owner verified as reachable on this printer (the exact test method was not recorded). Verify your own machine rather than assuming the same number.

## 7. Before you publish a config

Remove or check:

- The SAVE_CONFIG block: mesh data, PID values, and the probe `z_offset` are specific to your machine.
- Dated `printer-*.cfg` backups.
- `moonraker.conf`: trusted clients, API keys, and any authorization settings.
- The saved-variables file.
- Serial paths are not secrets, but are specific to your board.
- Logs. They contain hostnames and IP addresses.

## 8. What we haven't verified

- Input shaper: no measurements, and unknown behavior on the v0.12.0 fork.
- T1's `rotation_distance`, PID, and pressure advance (T1 was left near upstream values or temporarily matched to T0).
- How the Z travel of 400 mm was checked (not recorded), and whether it holds on other SV04 units.
- Other BLTouch variants. We only used the stock Creality-branded clone.
- STM-based boards.
- The effect of lowering the BLTouch `speed`.
