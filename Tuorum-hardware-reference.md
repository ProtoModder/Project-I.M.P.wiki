**[ToyBox-Riot](Home)**  /  Alpha  /  Hardware identification

# The Alpha with a separate ESP12F

A front button and a touchscreen can appear together on an older Alpha. The best clue is where the radio and microSD slot sit. With power disconnected, compare the [top and bottom views of both boards](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/README.md#identify-the-boards) and record the complete part numbers.

| What you find | Follow this reference |
|---|---|
| An ESP12F on a small board with its own microSD slot and cable to the controller | [Tuorum’s original module](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/Wifi%20Module/README.md) and the observations below |
| A basic LCD and an ESP beside a VET6 controller | [Jailbreak](Toybox-Alpha-Jail-Break-Mod) for the Pi and OctoPrint experiment. Check the display and USB connection separately. |
| An ESP32 on display PCB `C-00072-X-X-15` and a separate HC32F460 | [Alpha Link](firmware%E2%80%90guides#alpha-link) and [the HC32 settings report](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Toybox%20Alpha%20-%20ESP32%20and%20HC32F460/HC32F460/README.md) |
| A replacement Robin Nano or SKR Pico | [Robin Nano configurations](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/MKS_Robin_Nano_V1%20%28Tuorum%20Repo%29/README.md) or [SKR Pico conversion](firmware%E2%80%90guides#replacement-board-skr-pico) |

## Original board or repair?

Tuorum’s [controller notes](https://github.com/tuorum/Toybox-3D-Printer-Info/wiki/Printer-Controller) describe two factory boards related to the Robin Mini. The [project overview](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/README.md) and those notes differ on F103 and F303 markings. The VET6 suffix alone cannot settle that discrepancy.

The [repair account](https://github.com/tuorum/Toybox-3D-Printer-Info/wiki/My-Modifications) explains how the Robin Nano v1.2 entered the project. **The replacement Wi-Fi header can put power on the wrong pin of the original harness.** See the [connector and hotend observations](https://github.com/tuorum/Toybox-3D-Printer-Info/wiki/My-Hardware-Mods) before comparing parts. The three [configuration files](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/MKS_Robin_Nano_V1%20%28Tuorum%20Repo%29/README.md) disagree on travel and steps per unit. No verified mapping ties the archived binary to a particular stock board.

## How a print reached the controller

On the [ESP12F units](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/Wifi%20Module/README.md), the Wi-Fi board managed network access, cached the job on microSD and exchanged MKS serial messages with the motion board. Tuorum reported **115,200 baud** on that connection and **250,000 baud** on the [USB host connection](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/README.md). These are different interfaces.

- **Storage.** The reported cache began at byte 51,200. The [Alpha Link card survey](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.5.0/README.md) found text at a different location. An unmountable card can still contain print history. Keep raw backups private.
- **Slicing.** [Settings from two logged jobs](stock%E2%80%90slicer%E2%80%90settings) explain the old profile. The [Kiri:Moto file](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/toybox.km) is a separate example.
- **Firmware.** Compare the [Marlin settings and live controller readings](eeprom%E2%80%90and%E2%80%90klipper%E2%80%90settings). An ESP3D configuration header alone does not establish that a firmware migration succeeded.

## Browse the collection

The [annotated index](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/files.md) covers all 22 original paths and the companion wiki. The [ToyBox-Riot ZIP](https://github.com/ProtoModder/ToyBox-Riot/archive/refs/heads/main.zip) includes 21 original files. The [redacted ESP12F reference](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/redacted/README.md) preserves selected code at its original offsets. The full device capture remains excluded. **Never flash the partial image.** The [offline check](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/README.md#verify-the-bundled-files) verifies all included files and compares the eight older controller copies.

[Compare all layouts](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/README.md) · [Hardware modifications](hardware%E2%80%90modifications) · [Original research](https://github.com/tuorum/Toybox-3D-Printer-Info/tree/7a8fcb488ad08ef759131c606cd70c5a31f163ba)
