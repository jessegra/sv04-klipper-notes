# Klipper on the Sovol SV04 (IDEX): install guide for current Raspberry Pi OS (Debian 13, Python 3.13)

*Last updated: 2026-11-24. Status: tested end to end on one machine (see the table below).*

This guide supplements [Bully85/Sovol-SV04-Klipper](https://github.com/Bully85/Sovol-SV04-Klipper), the Klipper fork and configuration for the SV04. It does not replace that README. It records the extra steps needed on a current Raspberry Pi OS image (Debian 13 "trixie", Python 3.13), where the fork's pinned Python packages fail to build, plus the checks that caught problems along the way.

> **Not affiliated with the upstream maintainer.** Read the upstream README. Klipper and the Bully85 Klipper fork are licensed under the GNU GPL v3.0. Bully85/Sovol-SV04-Klipper (the configs, profiles, and firmware) has no license file and its README states no license (checked 2026-11-27), so its files are not copied here. These guides only link to and describe upstream files.

## Tested with

| Item | Version |
|---|---|
| Printer | Sovol SV04 (IDEX) |
| Mainboard | Creality V5.2.x-style board with a GigaDevice (GD) MCU |
| Klipper | Bully85 fork, v0.12.0-0-g1c8f683a (shows "dirty" after the Step 6 edit) |
| Moonraker / Mainsail | Moonraker v0.10.0-19, Mainsail v2.17.0 |
| Raspberry Pi | Raspberry Pi 4. 64-bit Debian 13 "trixie", kernel 6.12.x, Python 3.13 |
| Pi image | Mainsail OS, flashed with Raspberry Pi Imager |
| Host tools | PuTTY (SSH), WinSCP (file transfer), Mainsail (web UI) |

## Before you start

- **Back up first.** If you are replacing a working Marlin setup, save your current firmware and settings so you can go back.
- **Know your mainboard variant.** The SV04 shipped with two mainboard variants. The large square chip on the board is marked either GigaDevice (GD) or STMicroelectronics (STM). The upstream config has a section for each, and you uncomment the one that matches (Step 8).
- **Have the stock firmware available** (from Sovol) in case you need to return to Marlin or test the board.
- **Hardware:** a Raspberry Pi with a good power supply, a microSD card (8 GB or larger), a second SD card for flashing the mainboard (FAT32, 8 GB or smaller), and a data-capable USB cable from the Pi to the printer board.
- **PuTTY tips:** right-click pastes. Ctrl+V does not. Highlighting text copies it. If a pasted command leaves you at a `>` prompt, the shell is waiting for more input (usually an unmatched quote). Press Ctrl+C to cancel it.

> **Safety.** Turn the printer off at the PSU before plugging or unplugging connectors. Hot-plugging stepper or display cables can damage drivers.

## Step 1: Prepare the Raspberry Pi

1. In Raspberry Pi Imager, choose **Other specific-purpose OS, 3D printing, Mainsail OS**.
2. In the Imager's settings, set a hostname, username and password, your Wi-Fi details, and enable SSH.
3. Boot the Pi and find its IP address in your router. Reserve that address in the router (DHCP reservation) so it doesn't change.
4. Connect with PuTTY using the username and password you set.

If you use the pre-made image linked from the upstream README instead, follow the upstream notes for its default credentials.

## Step 2: Make sure KIAUH is available

KIAUH (Klipper Installation And Update Helper) may already be in your home folder (check with `ls ~/kiauh`). If it isn't:

```
cd ~
git clone https://github.com/dw-0/kiauh.git
```

Start it with `./kiauh/kiauh.sh`.

## Step 3: Add the fork as a custom Klipper repository

Older guides tell you to edit `klipper_repos.txt.example`. Current KIAUH versions use a menu instead:

1. In KIAUH open **Settings**, then **Switch Klipper source repository**.
2. Choose **A) Add repository**.
3. Enter the URL `https://github.com/Bully85/klipper` and the branch `master` (the fork has no `main` branch).
4. Back in the repository list, select the new entry by its number. Typing the repository name directly gives "Invalid option."
5. Confirm the switch.

## Step 4: If KIAUH fails with "Updating system package list failed"

You may see a notice that the Debian release "Version" value changed. Run this once in the shell, then repeat Step 3:

```
sudo apt-get update --allow-releaseinfo-change
```

After this, the switch got as far as the Python requirements step (Step 5). We did not check the apt output in detail, so if the update still fails, read the full output for the real error.

## Step 5: If the Python requirements fail to build (Python 3.13)

On current images the install can stop with `Failed building wheel for cffi` (the log shows `_PyErr_WriteUnraisableMsg`) and `greenlet`. The fork's requirements file pins versions from before Python 3.13 support. Newer releases fix it. In our case `cffi>=1.17.1` and `greenlet>=3.1.1` worked.

Look at the file first. The pins in your copy may differ, so adjust the patterns if needed:

```
cat ~/klipper/scripts/klippy-requirements.txt
```

Then change the pins and finish the install by hand:

```
sed -i 's/cffi==1.14.6/cffi>=1.17.1/' ~/klipper/scripts/klippy-requirements.txt
sed -i 's/greenlet==2.0.2/greenlet>=3.1.1/' ~/klipper/scripts/klippy-requirements.txt
cat ~/klipper/scripts/klippy-requirements.txt
~/klippy-env/bin/pip install -r ~/klipper/scripts/klippy-requirements.txt
~/klippy-env/bin/pip check
sudo systemctl restart klipper
```

Re-running KIAUH's "Switch repository" later may re-clone the repository and bring back the old pins, so redo this step if you do.

> **Expect a "dirty" Klipper entry in Mainsail's Update Manager** after this edit. It is harmless. See "Updating later" below.

## Step 6: Flash the mainboard

1. Download `firmware.bin` from the upstream release (the maintainer advises using the latest release rather than the main branch).
2. Format a small SD card as FAT32 with a 4096-byte allocation unit (8 GB or smaller). Put only `firmware.bin` on it.
3. Power the printer off and unplug the original touchscreen cable.
4. Insert the card, power on, and wait about a minute.
5. Power off and **remove the card**.

The repository ships a single `firmware.bin`. It worked on a GD board. STM boards are untested here, so follow the upstream README for them.

## Step 7: Copy the configuration

```
git clone https://github.com/Bully85/Sovol-SV04-Klipper.git ~/sv04-repo
cp -r ~/sv04-repo/config/SV04-with-display/* ~/printer_data/config/
```

Use the `SV04-with-display` folder if you are keeping the original touchscreen. Use the other subfolder if you aren't. Check the upstream README for current folder names.

## Step 8: Select your board variant

Open `printer.cfg` (Mainsail's config editor works) and uncomment the section for your board, STM or GD, and comment out the other.

## Step 9: Moonraker "invalid" warning

The upstream README describes a fix for Mainsail showing "invalid" in the Update Manager. Append `-g` to the `MOONRAKER_ARGS` line:

```
sudo nano ~/printer_data/systemd/moonraker.env
```

Save, reboot, then run the soft repair from the "invalid" indicator in Mainsail.

*This step comes from the upstream README. We did not need to confirm it separately on our machine, so treat it as unverified here.*

## Step 10: First-start checks

```
ls /dev/serial/by-id/
grep -n -A3 "^\[mcu\]" ~/printer_data/config/printer.cfg
tail -n 40 ~/printer_data/logs/klippy.log
```

The device name from the first command must match the `serial:` line under `[mcu]`. If `/dev/serial/by-id/` is empty, see the table below. The stock touchscreen only comes to life once Klipper connects.

## Updating later

These are precautions, not results we tested:

- **Don't update Klipper from Mainsail's Update Manager.** It is a fork, and the mainboard runs a prebuilt `firmware.bin` that matches it, so changing the host version could mismatch the firmware. A "hard recover" would also undo the Step 5 edit. Only update Klipper if the fork publishes a new release with a matching `firmware.bin`. The "dirty" label comes from the Step 5 edit and by itself does no harm.
- If you update the other components, a sensible order is Moonraker, then Mainsail, then Crowsnest and Sonar. Do the full system upgrade last, and only when you aren't printing.
- Back up `~/printer_data/config` before any update.

## If something goes wrong

| Symptom | Likely cause | What to do |
|---|---|---|
| KIAUH: "Updating system package list failed" | apt release info changed | Step 4 |
| `Failed building wheel for cffi` or `greenlet` | Pinned packages too old for Python 3.13 | Step 5 |
| Terminal stuck at `>` | Unmatched quote in a pasted command | Press Ctrl+C |
| No `/dev/serial/by-id/` device | USB cable is charge-only or loose, the printer is off, or the firmware flash did not complete | Check the cable and power, then see [troubleshooting.md](troubleshooting.md) section 3 |
| Pi has no network (IP 127.0.1.1) | Wi-Fi dropped | Use Ethernet, or reconnect with `sudo nmtui` |
| Mainsail shows "invalid" | Moonraker argument | Step 9 |

See [troubleshooting.md](troubleshooting.md) for the full list, including the Orca, heater, and BLTouch problems that show up after the install.

## Not verified

- STM-based boards (we only have a GD board).
- Step 9 (the Moonraker `-g` flag), which comes from the upstream README.
- Whether the Step 4 command was strictly needed. We ran it, and the install then continued.
- Updating Moonraker, Mainsail, or the OS. We did not do those updates while writing this.
- Exact KIAUH menu wording, which changes between versions.
- Whether other Raspberry Pi models behave identically.
- The upstream folder names and flashing details. Follow the upstream README if it disagrees with this guide.

## Credits

Built on the work of Bully85 (Klipper fork, configs, and firmware), the Klipper project, KIAUH, Moonraker, and Mainsail.
