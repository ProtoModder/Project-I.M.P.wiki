**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Firmware and controller choices

## 03 / Smart LCD firmware

**In development.** Scope and release details are TBD. There is no image to install from this guide. The smart LCD project is separate from the SKR Pico conversion and the Marlin reference files.

Keeping a basic LCD and a separate ESP Wi-Fi module beside the factory controller? See [01 / Jailbreak](Toybox-Alpha-Jail-Break-Mod). That mod runs OctoPrint on a Raspberry Pi without changing the printer firmware. It does not establish support for a smart LCD.

## Replacement board: SKR Pico

`02 / Klipper` · The original Alpha build used Klipper on a BIGTREETECH SKR Pico V1.0 with a Raspberry Pi Zero 2 host. See the [build log](Completed%E2%80%90Task) and [software notes](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/readme.md) before using the sample.

1. Review [Klipper installation](https://www.klipper3d.org/Installation.html) and the [board documentation](https://github.com/bigtreetech/SKR-Pico). Match the firmware build to your board and intended transport.
2. The build log records UART and the sample uses `/dev/ttyAMA0`. Its USB header is generic. USB flashing does not select the runtime transport.
3. Supply `mainsail.cfg` and `macros.cfg` on your host. Verify the actual stepper, heater, sensor and endstop pins. Do not copy PID values blindly.
4. Follow the [Klipper checks](https://www.klipper3d.org/Config_checks.html) before homing or heating. Stop if a sensor or switch behaves unexpectedly.

## Factory board: research only

[Tuorum’s bundled notes](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/MKS_Robin_Nano_V1%20%28Tuorum%20Repo%29/README.md) report a Marlin test on a GD32F303VET6. Do not assume it applies to the STM32F303VET6. The SKR Pico build does not verify Klipper on the original controller. An MKS Robin Nano v1.1 has been suggested as a reference, not a confirmed match. Check the actual board, microcontroller and display. Do not flash a reference image as a substitute for identification and a recovery plan.

## Reference repositories

- [MKS-Robin-Nano-V1.X](https://github.com/ProtoModder/MKS-Robin-Nano-V1.X): Robin Nano reference material for Marlin research.
- [MKS-TFT24-Firmware](https://github.com/ProtoModder/MKS-TFT24-Firmware): MKS display firmware reference, not a ToyBox-Riot release.
- [MKS-TFT-Hardware](https://github.com/ProtoModder/MKS-TFT-Hardware): MKS display hardware reference.
- [MKS-TFT](https://github.com/ProtoModder/MKS-TFT): General MKS display resources.

[Identify your hardware](Home) · [Hardware modifications](hardware%E2%80%90modifications)
