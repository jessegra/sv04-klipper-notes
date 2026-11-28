# Orca profiles and G-code for the SV04 IDEX modes

*Last updated: 2026-11-24. Companion to `install-guide.md` and `troubleshooting.md`.*

This page documents one way to run the SV04's single-head, dual, copy, and mirror modes from OrcaSlicer on Klipper. It uses **one printer preset per mode**, with the mode set by G-code after homing. Orca's own "Modes" grid is not used (see "Why not the Modes grid").

The G-code was written for the macros in the upstream Klipper config (`T0`, `T1`, `M605`, and so on). Read "What the Klipper side must provide" before copying anything.

> **Safety.** The mode macros move both carriages. Test each preset with a small print and your hand near the power switch. A carriage crash can damage the rail, belts, or toolhead.

## Presets at a glance

| Preset | Extruders in Orca | Mode line after `G28` | Heaters | Bed width in Orca | Status |
|---|---|---|---|---|---|
| Single T0 | 1 | `M605 S1`, then `T0` | T0 | Full | Confirmed |
| Single T1 | 1 | `M605 S1`, then `T1` | T1 | Right-hand reach (see notes) | Confirmed by owner (prime positions work) |
| Dual | 2 | `M605 S1`, then `T0` | Both | Full | Confirmed (alignment test) |
| Copy | 1 | `M605 S2` | Both | About half | Confirmed |
| Mirror | 1 | `M605 S3` | Both | About half | Confirmed |

*Status describes our machine. "Confirmed" means a test print worked.*

## What the Klipper side must provide

The G-code relies on these macros being defined in your Klipper config. In the upstream SV04 config they come from an IDEX configuration file that appears to be based on Klipper's dual-carriage example:

- `T0` and `T1`: park the active tool at its endstop side, switch the carriage and extruder, restore the position, and apply the T1 offsets.
- `_PARK_TOOL`: sends the active toolhead to its own endstop side. The end G-code uses it.
- `M605`: `S0` full control without autopark, `S1` full control with autopark, `S2` copy mode (optional `X` sets the spacing, default is half the bed width), `S3` mirror mode. `M605 S1` calls a `MODE_FULL_CONTROL` macro that is defined elsewhere in the config. Check that it exists with `grep -n -i MODE_FULL_CONTROL ~/printer_data/config/*.cfg`.
- `ACTIVATE_COPY_MODE` and `ACTIVATE_MIRROR_MODE`.
- `M106` and `M107` overrides. `M106 P0` drives the T0 fan, and any other `P` value drives the T1 fan. A plain `M106 S...` follows the active mode.
- `DC_VARS`, including `variable_bed_x_max`. We have `302` there. Copy spacing and the mirror axis come from it.
- A `[save_variables]` file holding `dual_x_offset` and `dual_y_offset`. `T1` reads them.
- Two extruders named `extruder` and `extruder1`, so `M104 T1 S...` and `M109 T1 S...` address the second heater.

This page does not include the macros' text, so check the upstream repository's license and file names. Your copy may differ from ours.

## Orca settings common to all presets

Set these on every preset. Everything else follows your own tuning.

- **Extruder offset (Printer settings, Extruders tab):** `0` and `0` on both extruder tabs. Klipper applies the real T1 offset.
- **Extruders count (Printer settings, Multimaterial page):** `1` for Single T0, Single T1, Copy, and Mirror. `2` only for Dual. With one extruder Orca emits no tool changes or per-tool temperatures, and the start G-code picks the head. Dual needs two so tool changes and temperatures are generated.
- **IDEX/IQEX Printer option (Multimaterial page, newer Orca builds):** off. It draws ghost copies and shifts toolpaths for firmware that offsets each carriage, which is not how Klipper's copy and mirror modes work here.
- **Change filament G-code and Pause G-code:** empty. The stock `M600` triggers an unload and pause in Klipper (see `troubleshooting.md`, section 5).
- **Pressure advance:** keep it in Klipper only, one value per extruder (`pressure_advance:` in `[extruder]` and `[extruder1]`), and leave Orca's pressure advance option off. Values are specific to your hotend and filament. We used `0.08` on both heads during testing, which is not a recommendation.
- **One filament in the Single, Copy, and Mirror presets.** Copy and mirror can only repeat T0's moves.

Our final values: retraction `1.25 mm` at `40 mm/s` and Z-hop `0.4 mm` (Orca's default). Treat these as a starting point and tune them for your filament and nozzle.

## Start G-code

All five presets use the same pattern. The comments mark what changes between them. We left the bed mesh out of our profiles. If you want it, see "Optional: bed mesh" after the end G-code.

### Dual (two extruders)

```
G90 ; use absolute coordinates
M83 ; extruder relative mode
M140 S[bed_temperature_initial_layer_single] ; set final bed temp
M104 T0 S150 ; temporary nozzle temps to prevent oozing during homing
M104 T1 S150
G4 S10 ; allow partial nozzle warmup
G28 ; home all axis
M605 S1 ; full-control mode, autopark on
T0 ; select toolhead 0
G1 Z50 F240
G1 X2 Y10 F3000
M104 T0 S[nozzle_temperature_initial_layer] ; set final nozzle temps
M104 T1 S[nozzle_temperature_initial_layer]
M190 S[bed_temperature_initial_layer_single] ; wait for bed temp to stabilize
M109 T0 S[nozzle_temperature_initial_layer] ; wait for nozzle temps to stabilize
M109 T1 S[nozzle_temperature_initial_layer]
G1 Z0.28 F240
G92 E0
G1 Y140 E10 F1500 ; prime the nozzle
G1 X2.3 F5000
G92 E0
G1 Y10 E10 F1200 ; prime the nozzle
G92 E0
```

This sets T1 to the same temperature as T0. For different filaments you will want a per-filament temperature placeholder for T1. We did not test the exact placeholder name, so check Orca's placeholder list for your version.

### Single T0

Same as Dual with the three T1 heating lines deleted (`M104 T1 S150`, `M104 T1 S[...]`, and `M109 T1 S[...]`).

```
G90 ; use absolute coordinates
M83 ; extruder relative mode
M140 S[bed_temperature_initial_layer_single] ; set final bed temp
M104 T0 S150 ; temporary nozzle temp to prevent oozing during homing
G4 S10 ; allow partial nozzle warmup
G28 ; home all axis
M605 S1 ; full-control mode, autopark on
T0 ; select toolhead 0
G1 Z50 F240
G1 X2 Y10 F3000
M104 T0 S[nozzle_temperature_initial_layer] ; set final nozzle temp
M190 S[bed_temperature_initial_layer_single] ; wait for bed temp to stabilize
M109 T0 S[nozzle_temperature_initial_layer] ; wait for nozzle temp to stabilize
G1 Z0.28 F240
G92 E0
G1 Y140 E10 F1500 ; prime the nozzle
G1 X2.3 F5000
G92 E0
G1 Y10 E10 F1200 ; prime the nozzle
G92 E0
```

### Single T1

Use `T1` in the selection and heating lines, and move the prime lines to the right-hand side, since T1 can't reach the left edge. `X298` and `X297.7` are the prime positions that worked on our machine. T1's reachable edge can differ between machines and carriage setups, so treat them as a starting point. Test with a small print and be ready to cut power.

```
G90 ; use absolute coordinates
M83 ; extruder relative mode
M140 S[bed_temperature_initial_layer_single] ; set final bed temp
M104 T1 S150 ; temporary nozzle temp to prevent oozing during homing
G4 S10 ; allow partial nozzle warmup
G28 ; home all axis
M605 S1 ; full-control mode, autopark on
T1 ; select toolhead 1
G1 Z50 F240
G1 X298 Y10 F3000 ; T1 prime start, worked on our machine
M104 T1 S[nozzle_temperature_initial_layer] ; set final nozzle temp
M190 S[bed_temperature_initial_layer_single] ; wait for bed temp to stabilize
M109 T1 S[nozzle_temperature_initial_layer] ; wait for nozzle temp to stabilize
G1 Z0.28 F240
G92 E0
G1 Y140 E10 F1500 ; prime the nozzle
G1 X297.7 F5000
G92 E0
G1 Y10 E10 F1200 ; prime the nozzle
G92 E0
```

**Status:** the owner reports the prime positions work and test cubes printed from T1 measured fine. We did not record a full test log. The parked T0 head limits how far left T1 can travel, so keep parts on the right, or use Orca's bed exclude area. If a move is out of range, Klipper stops with an error.

### Copy

One extruder. `T0` after `M605 S1` makes T0 primary and clears any offsets left by an earlier T1 print. `M605 S2` then puts T1 into copy mode. For a different spacing use `M605 S2 X<spacing>`.

```
G90 ; use absolute coordinates
M83 ; extruder relative mode
M140 S[bed_temperature_initial_layer_single] ; set final bed temp
M104 T0 S150 ; temporary nozzle temps to prevent oozing during homing
M104 T1 S150
G4 S10 ; allow partial nozzle warmup
G28 ; home all axis
M605 S1 ; full-control mode first, so the state is clean
T0 ; make T0 primary and clear any offsets left by an earlier T1 print
M605 S2 ; copy mode: T1 duplicates T0
G1 Z50 F240
G1 X2 Y10 F3000
M104 T0 S[nozzle_temperature_initial_layer] ; set final nozzle temps
M104 T1 S[nozzle_temperature_initial_layer]
M190 S[bed_temperature_initial_layer_single] ; wait for bed temp to stabilize
M109 T0 S[nozzle_temperature_initial_layer] ; wait for nozzle temps to stabilize
M109 T1 S[nozzle_temperature_initial_layer]
G1 Z0.28 F240
G92 E0
G1 Y140 E10 F1500 ; prime the nozzle
G1 X2.3 F5000
G92 E0
G1 Y10 E10 F1200 ; prime the nozzle
G92 E0
```

Set the Orca bed width to a little under the copy spacing. With `variable_bed_x_max: 302` the default spacing is 151 mm, and we used about 145 mm. The dual-mode XY offsets are not applied in copy mode in our setup. Print two copies and measure the spacing.

### Mirror

Identical to Copy except for the mode line:

```
M605 S3 ; mirror mode: T1 mirrors T0 around the bed center
```

Everything else is unchanged. In mirror mode T1 sits at the opposite end of the rail and mirrors T0's X moves around the bed center (X = 151 with our `variable_bed_x_max`). Orca only shows the T0 half, so leave a gap at the center for the mirrored part's brim and overhangs.

## End G-code (all presets)

This version is the one we used for Copy and Mirror. It turns off both nozzles, adds a short retract, runs the fans while the nozzle cools, lifts the gantry 100 mm above the print, parks the active head, and moves the bed toward the front.

```
M104 T0 S0 ; turn off toolhead 0 nozzle
M104 T1 S0 ; turn off toolhead 1 nozzle
M140 S0 ; turn off heatbed
M83 ; relative extrusion
G1 E-2 F2400 ; extra retract to relieve pressure
M106 S255 ; part fans to full while the nozzle cools
G4 S5 ; short dwell
G90 ; absolute coordinates
G1 Z{z_offset+min(max_layer_z+100, <SAFE_Z>)} F600 ; lift gantry 100 mm above the print, capped
_PARK_TOOL ; return the active toolhead to its own endstop side
M107 ; fans off now that the head is clear
G1 Y5 F{travel_speed*60} ; bed moves toward the front so the part is easy to reach
M84 X Y E ; disable X, Y and extruder motors
```

Replace `<SAFE_Z>` with a Z height you have **verified** the gantry can reach, minus a few millimeters. Do not simply use `printable_height`. Our Orca printable height and Klipper `position_max` were both set to 400, which the machine's owner verified on this printer (method not recorded). Your unit may differ. A cap that is too high can drive the gantry into the top of the frame.

- **Lift:** a 20 mm print parks at about 120 mm. A tall print gets a shorter lift rather than exceeding the cap.
- **`Y5`:** a low Y value that moves the bed toward the front in our setup. Check the direction on yours, and make sure it isn't below your part's lowest Y.
- **Stringing at pull-away:** we added the retract and fan dwell for this. We did not record the final result, so adjust the dwell first and the retract length second.
- **Single-head presets** can use the same end G-code. `M104 T1 S0` is harmless if T1 was never heated.

## Optional: bed mesh

We removed the bed mesh lines from our profiles for now. If you want one:

- **Load a saved mesh.** Add these after `T0` (Single and Dual), or after the `M605 S2` / `M605 S3` line (Copy and Mirror):
  ```
  BED_MESH_PROFILE LOAD=default
  BED_MESH_OUTPUT
  ```
  `BED_MESH_OUTPUT` prints the loaded matrix in the console so you can see it loaded. If no `default` profile exists, the print stops with an error, which is better than silently printing without one.
- **Mesh every print.** Heat the bed first, then probe with the probe's head active:
  ```
  T0
  M190 S[bed_temperature_initial_layer_single]
  BED_MESH_CALIBRATE
  ```
  In Copy and Mirror presets, run `BED_MESH_CALIBRATE` before `M605 S2` or `M605 S3`, because the second carriage follows every move in those modes.
- **No mesh.** Put `BED_MESH_CLEAR` where the load lines would be so a mesh left from earlier doesn't apply.
- Never put `SAVE_CONFIG` in start G-code. It restarts Klipper.
- Re-mesh after changing the nozzle, probe offset, bed tram, or Y endstop.

## Calibrating the T1 offsets (dual mode)

Alignment between the two heads comes from Klipper, not Orca:

- **XY:** print a pattern with both heads and measure the misalignment, then run `XY_offset_dual X_OFFSET=<x> Y_OFFSET=<y>` in the console. It stores the values in the `[save_variables]` file. `T1` applies them every time it runs.
- **Z:** `T1` applies `variable_offset_z` from `DC_VARS`. For live testing, run `SET_GCODE_VARIABLE MACRO=DC_VARS VARIABLE=offset_z VALUE=<value>`, which resets on restart, then write the final value into the config. Adjust in 0.02 to 0.05 mm steps.
- Back up the saved-variables file with your config. If it goes missing, `T1` errors until you re-run `XY_offset_dual`.

We aligned the heads on our own machine with a test print. The offset values themselves are specific to your machine.

## Why not the Modes grid?

Orca's IDEX Modes grid emits G-code before the machine start G-code, which means before `G28`. The mode macros move the carriages and need a homed printer, so putting them there would fail. Separate presets with the mode line after `G28` are simpler to debug. If you want the plate-level mode switching and ghost previews, it would need extra macros that record the mode and apply it after homing. We did not build or test that.

## Sharing the presets

- In Orca use **File, Export, Export Preset Bundle**. A "Printer config bundle (.orca_printer)" contains a printer preset with its connected filament and process presets. Others import it with **File, Import, Import Configs**. A 3MF project holds only the presets used in that one project, so it makes a better ready-to-slice example than a profile library.
- Ship the plain-text G-code from this page as well. It can be read and diffed without Orca.
- **Check the exported files before publishing.** Open them in a text editor and look for a print host, IP address, or API key. We did not verify what a bundle includes. Also note the Orca version in the README.

## What we haven't verified

- The Single T1 prime positions on other machines. They worked on ours, but no detailed test log was kept.
- STM-based boards.
- Whether `<SAFE_Z>` is safe on your machine. It is the reader's responsibility to measure it.
- Different filaments on each head in Dual mode.
- Orca's Modes grid with the extra macros mentioned above.
- Extruder count is confirmed as set in our presets: 2 for Dual, 1 for the other presets. We did not record the final state of the IDEX/IQEX option, so check that yours is off.
