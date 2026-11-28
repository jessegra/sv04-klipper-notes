# Klipper on the Sovol SV04 (IDEX): notes for a current Raspberry Pi OS

Notes, fixes, and slicer profiles from converting a Sovol SV04 from Marlin to Klipper on a current Raspberry Pi OS image (Debian 13, Python 3.13), and running its single-head, dual, copy, and mirror modes from OrcaSlicer.

This repository **supplements** [Bully85/Sovol-SV04-Klipper](https://github.com/Bully85/Sovol-SV04-Klipper), which provides the Klipper fork, the printer configuration, and the mainboard firmware. Read that README first. Nothing here replaces it.

> **Not affiliated with the upstream maintainer.** This is one person's record of what worked on one machine. It comes with no warranty. Flashing firmware and modifying a printer can damage it. You are responsible for your own hardware.

## Status

- Tested on **one** printer with a **GigaDevice (GD)** mainboard. STM boards are untested.
- Each guide labels its claims as **Confirmed**, **Suggested**, **Untested**, or **Unresolved**, so you can tell what was actually verified.
- The printer is stock except for a replacement Y endstop bracket that adds a few millimeters of Y travel. The bracket is optional, and nothing in these guides depends on it.

## Guides

| File | What it covers |
|---|---|
| [docs/install-guide.md](docs/install-guide.md) | Installing the fork with KIAUH on a current Pi image, including the Python 3.13 fixes the upstream steps don't cover |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Problems we hit and what fixed them: the `M600` unload at print start, the second heater not heating, BLTouch deploy failures, and more |
| [docs/profiles.md](docs/profiles.md) | One OrcaSlicer printer preset per mode, with the full start and end G-code for single T0, single T1, dual, copy, and mirror |
| [docs/klipper-config.md](docs/klipper-config.md) | The Klipper settings we touched: BLTouch, extruders, input shaper for two carriages, and what to remove before publishing a config |
| [docs/configuration-summary.md](docs/configuration-summary.md) | A one-page record of the finished setup: hardware, versions, every changed setting, the Orca presets, fixes, and what is still open |

Suggested reading order: the install guide, then the troubleshooting guide as problems come up, then profiles and Klipper notes once the printer is running. The configuration summary gives an overview of the finished setup at any point.

## Tested with

| Item | Version |
|---|---|
| Printer | Sovol SV04 (IDEX) |
| Mainboard | Creality V5.2.x-style board, GD MCU |
| Klipper | Bully85 fork, v0.12.0-0-g1c8f683a (shows "dirty" after our requirements edit) |
| Moonraker / Mainsail | Moonraker v0.10.0-19, Mainsail v2.17.0 |
| Raspberry Pi | Raspberry Pi 4. 64-bit Debian 13 "trixie", kernel 6.12.x, Python 3.13 |
| Pi image | Mainsail OS, flashed with Raspberry Pi Imager |
| Slicer | OrcaSlicer 2.5.1 |
| Host tools | PuTTY, WinSCP, Mainsail |

## Quick summary of what's different from the upstream steps

- KIAUH's "Add repository" menu replaces the old `klipper_repos.txt.example` file edit.
- On Python 3.13 the fork's pinned `cffi` and `greenlet` versions fail to build. Bumping the pins fixed it.
- Orca's stock `Change filament G-code` of `M600` makes Klipper unload filament and pause. Empty it.
- Klipper's `M104` and `M109` heat only the active toolhead unless given a `T` index, so the second heater needs explicit `T1` commands.
- If the BLTouch fails after a few mesh points with `stow_on_each_sample: False`, add `probe_with_touch_mode: True`.

Details and caveats are in the guides.

## Safety

- Power the printer off before plugging or unplugging connectors.
- The dual-carriage macros move both carriages. Test each mode with a small print and be ready to cut power.
- Verify physical travel yourself before trusting any Z or Y limit, and before using a lift height in the end G-code. A number that is too high can drive the gantry into its stop.
- Don't publish or share files containing your Wi-Fi details, API keys, IP addresses, or logs. See the checklist at the end of [docs/klipper-config.md](docs/klipper-config.md).

## Contributing

Results from other machines are the most useful thing you can add, especially:

- STM-board printers.
- Different Raspberry Pi models and OS images.
- Newer or older versions of the fork, Klipper, or Orca.
- Corrections. If a step failed for you, open an issue with the exact error text, the guide and section, and your versions.

## Credits

Built on the work of [Bully85](https://github.com/Bully85/Sovol-SV04-Klipper) (the SV04 Klipper fork, configuration, and firmware), the [Klipper](https://www.klipper3d.org/) project (whose documentation the input shaper section follows), [KIAUH](https://github.com/dw-0/kiauh), Moonraker, Mainsail, and OrcaSlicer.

## License

The documents in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them if you give credit and indicate changes.

This license covers only the original text here. It does not cover upstream files. Before copying any upstream files or macro text into this repository, check the licenses of Bully85/Sovol-SV04-Klipper and Klipper, keep their notices, and credit them. The guides currently link to upstream files and describe them rather than copying them, with one short configuration snippet adapted from Klipper's documentation.
