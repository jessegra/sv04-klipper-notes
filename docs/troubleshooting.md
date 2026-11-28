# Troubleshooting: Klipper on the Sovol SV04 (IDEX)

*Last updated: 2026-11-24. Companion to `install-guide.md`.*

Every entry below has a status:

- **Confirmed** means it happened on our machine and the fix worked.
- **Suggested** means we offered it as a likely fix or diagnostic, but we did not see it confirmed.
- **Unresolved** means we never isolated the cause.

Placeholders: `<user>` is your Linux username, `<pi-ip>` is the Pi's address.

> **Safety.** Turn the printer off at the PSU before plugging or unplugging connectors.
## Contents

1. [Terminal and PuTTY](#1-terminal-and-putty)
2. [Installing Klipper with KIAUH](#2-installing-klipper-with-kiauh)
3. [Pi cannot see the printer board (USB and MCU)](#3-pi-cannot-see-the-printer-board-usb-and-mcu)
4. [Network and login](#4-network-and-login)
5. [Print start and end behavior (Orca)](#5-print-start-and-end-behavior-orca)
6. [Heaters and fans on the second toolhead](#6-heaters-and-fans-on-the-second-toolhead)
7. [Probe and bed mesh](#7-probe-and-bed-mesh)
8. [Print quality (unresolved items)](#8-print-quality)
9. [Mode switching (single, dual, copy, mirror)](#9-mode-switching)
10. [Build size and Z limits](#10-build-size-and-z-limits)
11. [Useful diagnostic commands](#11-useful-diagnostic-commands)

---

## 1. Terminal and PuTTY

| Problem | Cause and fix | Status |
|---|---|---|
| Ctrl+V doesn't paste | PuTTY pastes with a right-click or Shift+Insert. Highlighting text copies it automatically. Ctrl+C in a terminal cancels a command, it does not copy. | Confirmed |
| After pasting a command the prompt is just `>` | The shell is waiting for more input, usually an unmatched quote from a "smart quote" or a split line. Press **Ctrl+C**. If that fails, Ctrl+D. Then run long commands in smaller pieces. | Confirmed |
| `dmesg -w` never returns the prompt | It watches for new messages forever. Press **Ctrl+C**. To see only new messages, clear the buffer first with `sudo dmesg -C`, repeat the action, then run `dmesg \| tail -n 20`. | Confirmed |
| Stuck in `nano` | **Ctrl+X**, then **N** to discard, or **Y** to save. | Confirmed |
| nano says `Error writing ...: No such file or directory` | The path is relative to the wrong folder or the file doesn't exist. Exit with Ctrl+X, N. `pwd` and `ls` show where you are. In our case the file turned out to be obsolete (see section 2). | Confirmed |
| Two sessions at once | PuTTY (SSH) and WinSCP (SFTP) can be connected to the same Pi at once. Don't edit the same file in both. | Suggested |

## 2. Installing Klipper with KIAUH

### The `klipper_repos.txt.example` instructions don't apply

- **Symptom:** the upstream README says to edit `kiauh/klipper_repos.txt.example`. In our case that file was empty and nano wouldn't save it.
- **Cause:** current KIAUH versions use an interactive menu instead.
- **Fix:** KIAUH, **Settings**, **Switch Klipper source repository**, **A) Add repository**. Enter the fork's URL and branch (`master`). Then pick the new entry by its number.
- **Status:** Confirmed.

### "Invalid option! Please select a valid option" when typing the repository name

- **Cause:** the menu only accepts the letters shown (A, R, B) and the numbers of existing entries.
- **Fix:** add the repository with `A` first, then enter the number it gets.
- **Status:** Confirmed.

### "Updating system package list failed" (KIAUH traceback)

- **Cause:** apt refused to continue after the Debian release info changed (the log shows "changed its 'Version' value").
- **Fix:** `sudo apt-get update --allow-releaseinfo-change`, then retry. The switch then got as far as the Python requirements step. If it still fails, read the full apt output for the real error.
- **Status:** Confirmed in the sense that the install continued afterward. The exact cause of the failure wasn't isolated.

### `Failed building wheel for cffi` and `greenlet`

- **Symptom:** KIAUH stops at "Installing Python requirements". The compiler log includes `_PyErr_WriteUnraisableMsg` for `cffi`.
- **Cause:** the fork's `klippy-requirements.txt` pins `cffi==1.14.6` and `greenlet==2.0.2`, which are too old to build on Python 3.13. Installing more system headers does not help.
- **Fix:**
  ```
  sed -i 's/cffi==1.14.6/cffi>=1.17.1/' ~/klipper/scripts/klippy-requirements.txt
  sed -i 's/greenlet==2.0.2/greenlet>=3.1.1/' ~/klipper/scripts/klippy-requirements.txt
  ~/klippy-env/bin/pip install -r ~/klipper/scripts/klippy-requirements.txt
  ```
  Check the pins in your copy first (`cat ~/klipper/scripts/klippy-requirements.txt`) and adjust the patterns if they differ.
- **Notes:** run the pip command directly instead of re-running the KIAUH switch, which could re-clone the repository and restore the old pins. Mainsail's Update Manager will then show Klipper as "dirty". That is expected.
- **Status:** Confirmed.

### Mainsail Update Manager shows Klipper as "dirty"

- **Cause:** the requirements file edit above.
- **Fix:** nothing, but don't use "Recover" or "Update" on Klipper. See `install-guide.md`, "Updating later".
- **Status:** Confirmed that the label appears. The advice about not updating is a precaution.

## 3. Pi cannot see the printer board (USB and MCU)

### Klipper says it can't open the serial port

- **Symptom:** `klippy.log` contains `Unable to open serial port ... No such file or directory`, and `ls /dev/serial/by-id/` says no such file or directory.
- **Meaning:** the Pi isn't seeing the board over USB at all. This is a connection problem, not a firmware problem.
- **Check:**
  ```
  lsusb
  ls /dev/serial/by-id/
  dmesg | tail -n 20
  tail -n 40 ~/printer_data/logs/klippy.log
  ```
  A USB-serial device (the log showed vendor `1a86`) should appear. If it does, make sure the name matches the `serial:` line under `[mcu]` in `printer.cfg`.
- **If no device appears:** check that the USB cable is a data cable (not charge-only), that it is fully seated at both ends, that the printer is powered on, and that the firmware flash in the install guide completed. Try another cable or another Pi USB port. *(Suggested.)*
- **Status:** Confirmed as the first diagnostic.

### If you disable a runout sensor

If you leave a runout sensor unplugged, comment out its `[filament_switch_sensor ...]` section so a floating pin can't trigger a pause. *(Suggested.)*

## 4. Network and login

### The Pi has no network (hostname resolves to 127.0.1.1)

- **Cause:** Wi-Fi was disconnected. In our case it had been working before.
- **Fix:** with a monitor and keyboard, or over Ethernet, run `sudo nmtui` and use **Activate a connection** to reconnect the Wi-Fi network. This is what restored it for us.
  If you prefer plain commands (suggested, not what we used):
  ```
  nmcli device status
  sudo nmcli device wifi connect "YourNetworkName" --ask
  ```
  If Wi-Fi is blocked, check `rfkill list` and set the WLAN country in `sudo raspi-config`.
- **Prevention:** reserve the Pi's IP in your router. Mainsail is usually also reachable by hostname with `.local` added.
- **Status:** Confirmed for `sudo nmtui`. The plain `nmcli` commands are suggested. We did not record the underlying reason Wi-Fi dropped.

### The console login prompt keeps asking for a password

The login on an attached monitor is separate from SSH, and the same user and password apply. You don't need to sign in there for PuTTY, Mainsail, or printing.

## 5. Print start and end behavior (Orca)

### The printer ejects a long length of filament and pauses right after the prime line

- **Symptom:** after homing and priming, a large retraction happens and the print pauses. The Mainsail console shows nothing useful, because commands from a running file aren't echoed.
- **Cause:** Orca's **Change filament G-code** field contained `M600` (a Marlin default). In Klipper's macros `M600` does an unload and pause. It also appears around the first `T0`.
- **How to confirm:**
  ```
  grep -c "^M600" yourfile.gcode
  grep -n -B6 -A3 "M600" yourfile.gcode | head -n 40
  ```
- **Fix:** in Orca, **Printer settings, Machine G-code, Change filament G-code**, delete the `M600` and leave the field empty. Do the same for **Pause G-code** if it contains `M600`. Re-slice.
- **Status:** Confirmed.
- **Note:** we first suspected the runout sensor because removing filament changed the behavior. The sensor was not the cause of the long retract.

### The gantry travels to the top of Z at the end of a print

- **Cause:** the stock Orca end G-code includes `G1 Z{z_offset + printable_height - 10}`. With the printable height set to 400, that is about 390 mm.
- **Fix:** replace the lift with a capped value, for example:
  ```
  G1 Z{z_offset+min(max_layer_z+100, 300)} F600
  ```
  Use your own verified safe height in place of 300. See section 10.
- **Status:** Confirmed that the stock line causes it. The 100 mm lift version worked in our test print.

### Stringing when the final toolhead pulls away

- **Fix we used:** an extra short retract before the lift, part fans on with a short dwell to cool the nozzle, then the lift, then fans off. Raise the dwell before raising the retract length. Avoid very long retracts on a direct-drive head.
- **Status:** Suggested. We did not record the results.

### The bed moves the wrong way at the end of a print

The stock `G1 Y50` goes to a fixed position, so the bed's direction depends on where the print ended. Pick a Y that always moves the bed toward the front for easy part removal (we used `Y5`). The direction depends on how your Y axis is set up. *(Suggested. We did not record the result.)*

## 6. Heaters and fans on the second toolhead

### The second toolhead doesn't heat, and it grinds the filament when it activates

- **Cause:** Orca's plain `M104 S...` and `M109 S...` only affect the active toolhead (T0). Klipper's `M104` and `M109` accept a `T` index, so `M104 T1 S...` heats the second head. The grinding is the second extruder pushing into cold plastic.
- **Fix:** add per-tool heating to the start G-code, and per-tool shutoff to the end G-code:
  ```
  M104 T1 S[nozzle_temperature_initial_layer]
  M109 T1 S[nozzle_temperature_initial_layer]
  ```
  and `M104 T0 S0` plus `M104 T1 S0` at the end. Only include the T1 lines in profiles that use T1.
- **Optional protection:** set `min_extrude_temp` in both extruder sections so Klipper stops with an error instead of grinding. *(Suggested, not tested.)*
- **Status:** Confirmed that the heating and cooling worked after these changes.

### Fan on the wrong toolhead

The `M106` override sends any `P` value other than 0 to the second fan. A line like `M106 P3 S255` in Orca's filament start G-code therefore runs the T1 fan. Check the filament start and end G-code in each profile. This comes from reading the macro file. *(Suggested.)*

## 7. Probe and bed mesh

### "BLTouch failed to deploy" after a few mesh points

- **Symptom:** homing works. `BED_MESH_CALIBRATE` probes two to four points, the probe blinks red, and the next point fails to deploy. Before that, probing had worked. The pin test (`pin_down`, `touch_mode`, `QUERY_PROBE`) passed.
- **Cause:** `[bltouch]` had `stow_on_each_sample: False`, which leaves the pin down between probes, without `probe_with_touch_mode: True`. Klipper's documentation recommends touch mode with that setting.
- **Fix:** add this to `[bltouch]`, then `RESTART`:
  ```
  probe_with_touch_mode: True
  ```
- **Related:** `BLTOUCH_DEBUG COMMAND=reset` clears the blinking-red state. Don't set `pin_up_reports_not_triggered` or `pin_up_touch_mode_reports_triggered` to False on a genuine BLTouch unless the pin tests call for it. With `stow_on_each_sample: False` the pin stays down during horizontal moves, so keep enough Z clearance.
- **Status:** Confirmed.

### The saved mesh isn't being used by prints

- Klipper does not load a mesh by itself. Add `BED_MESH_PROFILE LOAD=default` to the start G-code, after homing, and `BED_MESH_OUTPUT` to print the loaded matrix as a check.
- `BED_MESH_CALIBRATE` only makes the new mesh active in memory. A restart discards it unless you run `SAVE_CONFIG`. Never put `SAVE_CONFIG` in start G-code, because it restarts Klipper and kills the print.
- Re-mesh after any change to the probe offset, nozzle, bed tram, or endstop position. A stale mesh can add Z wobble.
- To print without a mesh, put `BED_MESH_CLEAR` in the start G-code so the result doesn't depend on an earlier session.
- **Status:** Suggested. We later removed the mesh lines from our own profiles.

## 8. Print quality

These items had no single confirmed root cause. They're here so others can compare notes.

### Wrinkled walls on one toolhead only (Unresolved)

- **Symptom:** the same filament printed cleanly on T1 and wrinkled on T0, in Orca but not in the old Marlin/Cura profile.
- **Ruled out or checked:** filament (swapped between heads), `rotation_distance` and PID (similar on both), pressure advance (matched on both heads).
- **Changed before it improved:** a worn T0 nozzle replaced, belts tightened, slicer settings adjusted, pressure advance re-enabled on T0, accelerations lowered. We didn't isolate which change helped.
- **Worth checking:** a stale bed mesh after moving the Y endstop, per-head part cooling, and the two filament slots in Orca having different settings.

### Under-extrusion on the resonance test tower (Unresolved)

The high speed of the test can exceed what the hotend melts. Lowering temperature to reduce stringing lowers that limit too. Run a slow extrusion test (for example `G1 E50` at F180, F300, F420) and watch for clicking.

### Stringing (Unresolved)

Calibrate in this order: dry filament, PID, `rotation_distance`, temperature, pressure advance, then retraction. Keep pressure advance in one place only, either Klipper or Orca. Both heads need their own values.

### `rotation_distance` calibration method (Confirmed)

Heat the nozzle, mark the filament 120 mm above the extruder, run `M83` then `G1 E100 F60`, and measure how much was taken in. New value = old value × (actual ÷ requested). We measured 96 mm of 100 on `7.680`, so the new value was `7.680 × 0.96 = 7.373`. Repeat to confirm.

## 9. Mode switching

- Klipper's copy and mirror modes persist until another `M605` runs. Each Orca profile should set its mode explicitly after `G28`, and then select the toolhead if it is a single-head profile.
- Copy and mirror modes halve the usable bed width. Set the Orca bed width accordingly.
- Never run mode-switching macros before `G28`. They move the carriages. This is why the Orca "Modes" grid, which emits G-code before the machine start G-code, is not used in our profiles.
- Copy mode did not apply the dual-mode XY offsets in our setup, and the shared bed means Y can't be corrected per head. Measure the spacing on a test print.
- **Status:** Confirmed for our copy and mirror profiles. Details are in [profiles.md](profiles.md).

## 10. Build size and Z limits

- Orca's bed size is only a preview. Klipper's `position_min` and `position_max` are software limits. They don't add physical travel.
- **Test physical travel before trusting a limit.** Home, then jog Z or Y in small steps and stop before anything binds. Our Z `position_max` and Orca's printable height were both set to 400, which the machine's owner verified on this printer (method not recorded). We still capped parking moves with `min(...)`.
- We gained extra Y travel with a **new endstop bracket**. Moving the endstop changes where Y=0 sits. After doing this, re-measure Y=0, redo the bed mesh, and recheck the prime line.
- Driving a mechanical endstop past its trigger point can crush the switch.

## 11. Useful diagnostic commands

```
tail -n 40 ~/printer_data/logs/klippy.log          # why Klipper stopped
grep -i -E "bltouch|probe" ~/printer_data/logs/klippy.log | tail -n 25
dmesg | tail -n 20                                  # USB and kernel messages
vcgencmd get_throttled                              # 0x0 means the Pi's power is fine
lsusb ; ls /dev/serial/by-id/                       # is the board visible?
grep -n -i "^\[gcode_macro" ~/printer_data/config/*.cfg   # list all macros
SET_VELOCITY_LIMIT                                  # Mainsail console: show current limits
SET_PRESSURE_ADVANCE                                # Mainsail console: show active PA
QUERY_PROBE                                         # Mainsail console: probe state
```

Back up `~/printer_data/config` before experimenting, and include the saved variables file (the one named by `[save_variables]`), since it holds the dual-carriage offsets.

## Not covered or not verified

- STM-based boards.
- Whether other Raspberry Pi models behave the same.
- Why Wi-Fi dropped in the first place.
- Anything in sections 8 and 10 marked unresolved or suggested.
