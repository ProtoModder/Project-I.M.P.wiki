# ToyBox-Riot / Field manual

**Toybox Alpha** · [Files](https://github.com/ProtoModder/ToyBox-Riot) · [Printable parts](https://github.com/ProtoModder/ToyBox-Riot/blob/main/3D%20Models/README.md) · [Report a problem](https://github.com/ProtoModder/ToyBox-Riot/issues)

**Jailbreak mod (OctoPrint piggyback):** OctoPrint runs on a Raspberry Pi. No printer firmware changes or flashing are required.

**Hardware:** Look for a basic (“dumb”) LCD and a separate ESP Wi-Fi module beside the factory controller. The original build used a VET6 board. With that layout, both GD32F303VET6 and STM32F303VET6 are expected to work, but testing on both chips has not been confirmed.

**Smart LCD revision:** Custom firmware is in active development. Scope and release details are TBD.

Start with the controller. If you still use the Toybox app, read the factory-board notes before ordering a replacement.

| Build | What changes | Status |
| --- | --- | --- |
| [Jailbreak mod: OctoPrint on a Raspberry Pi](Toybox-Alpha-Jail-Break-Mod) | A Pi Zero 2 runs OctoPrint alongside the original electronics. | Preliminary |
| [SKR Pico + Klipper](firmware%E2%80%90guides) | A replacement controller runs the printer with a Pi Zero 2 host. | Tested on the original build |

## At the bench

- [Before you start](Introduction): identify your hardware and plan how to put it back.
- [Hardware modifications](hardware%E2%80%90modifications): board mounts, mechanical work and prototypes.
- [EEPROM and Klipper reference](eeprom%E2%80%90and%E2%80%90klipper%E2%80%90settings) and [Stock slicer settings](stock%E2%80%90slicer%E2%80%90settings): compare settings before making changes.
- [Frequently asked questions](faqs): compatibility, recovery and support.

## Project notes

[Build log](Completed%E2%80%90Task) · [Roadmap](to%E2%80%90do%E2%80%90list) · [Contribute a test result](https://github.com/ProtoModder/ToyBox-Riot/blob/main/CONTRIBUTING.md)

An independent ProtoModder project. Not affiliated with Toybox Labs.