**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# EEPROM and Klipper reference

Identify the [motion board](Tuorum-hardware-reference) first. A configuration file shows what an author selected at build time. A controller reply shows what was active during one session. Neither proves the values saved in EEPROM after a restart.

## Motion Configuration

All values below are steps per unit. The [Robin Nano comparison](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/MKS_Robin_Nano_V1%20%28Tuorum%20Repo%29/README.md) links the exact headers and the corresponding legacy text file.

| Source | X | Y | Z | Extruder |
|---|---:|---:|---:|---:|
| [Legacy Robin Nano text](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/Printer%20Controller/MKS_Robin_Nano_V1/MKS_Robin_Nano_V1_old_firmware/robin_nano_cfg.txt) | 94 | 94 | 385 | 92.617 |
| [MKS Marlin 2.x](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/Printer%20Controller/MKS_Robin_Nano_V1/MKS_Marlin_2x/Configuration.h#L920) | 94.1177 | 94.1177 | 390 | No fourth entry |
| [Marlin 2.1.2](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/Printer%20Controller/MKS_Robin_Nano_V1/Marlin-2.1.2/Configuration.h#L1170) | 93.5 | 93.4 | 390 | 92.617 |
| [HC32F460 runtime report](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Toybox%20Alpha%20-%20ESP32%20and%20HC32F460/HC32F460/README.md) | 94.12 | 94.12 | 400 | 92.62 |

The close X and Y values in the MKS and HC32 rows hide a difference on Z. Mixing rows would produce a configuration with no single source.

## Printer Dimensions and Limits

The three Robin Nano configurations give X/Y pairs of 80/80, 80/84 and 76/80 mm respectively. All three specify a Z maximum of 94 mm. The HC32 settings reply does not establish physical travel. An older [ToyBox-Riot table](https://github.com/ProtoModder/ToyBox-Riot/wiki/eeprom%E2%80%90and%E2%80%90klipper%E2%80%90settings/9309d1e092b3891dfe9802699b9d43ef2b211bf0) listed 98 mm for Z without a matching measurement. Keep that figure separate from the file values.

Klipper uses `position_min` and `position_max` in the appropriate stepper sections. See the [configuration reference](https://www.klipper3d.org/Config_Reference.html#stepper) and compare the [SKR Pico example](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Klipper%20Config/printer.cfg) only on matching hardware.

## Temperature and Retraction Settings

The [logged print settings](stock%E2%80%90slicer%E2%80%90settings) include a 2 mm slicer retraction. This differs from the older table’s 3 mm firmware value. Identify which component handles retraction. A recorded job temperature, a PID tuple and a maximum temperature each describe a different quantity. The historical table cannot establish a safe heater limit for your machine.

## Additional Notes

For a directly driven axis with known motor and driver settings, [Klipper’s rotation distance guide](https://www.klipper3d.org/Rotation_Distance.html#obtaining-rotation_distance-from-steps_per_mm-or-step_distance) gives

`rotation_distance = full_steps_per_rotation × microsteps / steps_per_mm`

For example, 200 full steps per turn and 16 microsteps at 400 steps/mm yield 8 mm per turn. That example does not identify the motor, microstepping or gearing in any of these printers. Account for a separate gear ratio when applicable and check the actual mechanics.

## References

- [Tuorum's Repository](https://github.com/tuorum/Toybox-3D-Printer-Info)
- [RepRap G-code Wiki](https://reprap.org/wiki/G-code)
- [Klipper Documentation](https://www.klipper3d.org/)

---

Record your own settings before making changes.
