# ToyBox-Riot / Field manual

**Toybox Alpha** · [Project files](https://github.com/ProtoModder/ToyBox-Riot) · [Before you start](Introduction) · [Report a problem](https://github.com/ProtoModder/ToyBox-Riot/issues)

## Identify your hardware

Disconnect power before opening the printer. Check the display and look for a separate Wi-Fi module beside the controller. A board suffix or a model filename alone won’t identify your printer generation.

**Raspberry Pi supplied with the printer?** [Read the original Pi software notes](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Toybox%20Alpha%20-%20Raspberry%20Pi/README.md). The export identifies independent motion and LCD connections. See the [Alpha Link cancellation comparison](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/cancel-review.md) for what can be learned from the older sender.

**Separate radio and microSD board?** [Compare tuorum’s controller and ESP12F photographs](Tuorum-hardware-reference) before choosing a project. The guide distinguishes original hardware from the Robin Nano repair.

### [01 / Jailbreak](Toybox-Alpha-Jail-Break-Mod)

**Basic LCD and a separate ESP Wi-Fi module beside the factory controller.** The Pi Zero 2 runs OctoPrint. No printer firmware changes required. The guide is preliminary. If you still use the Toybox app, test each control path separately. Do not let two hosts drive the printer at once.

The original build used a VET6 board. With that display and ESP layout, the mod is expected to work on both GD32F303VET6 and STM32F303VET6. Testing on both chips has not been confirmed.

### [02 / Klipper](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/readme.md)

**Replacement controller.** The original build ran Klipper on an SKR Pico with a Pi Zero 2 host. Check the [board and firmware notes](firmware%E2%80%90guides#replacement-board-skr-pico) before using the sample configuration.

<a name="03--smart-lcd-firmware"></a>
<a name="alpha-link"></a>

### [03 / Alpha Link](firmware%E2%80%90guides#alpha-link)

**ESP32 touchscreen and separate HC32F460 motion controller.** The ESP32 module sits on the display board. Alpha Link replaces the application on that board and keeps the factory motion firmware. The [20-version archive](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/README.md) documents the research.

**Not ready for use.** Alpha Link was built and compiled with AI assistance. There is no public loader. The [heater shutdown warning](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md) on 0.8.2 was a false positive. The operator physically checked the printer and confirmed there was no heater fault. In a [separate 0.8.6 test](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md#follow-up-tests), the controller reported zero drive on two rechecks. Physical heater power cutoff remains unverified.

**[Alpha Link 0.9.1](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.9.1/README.md)** adds the Home all lift. Browse [13 Bridge UI screens](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.9.1/media/README.md) with sample data or read about the two local emulators in [Emulator research](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/emulators.md).

[![Bridge dashboard with simulated readings](https://raw.githubusercontent.com/ProtoModder/ToyBox-Riot/main/Software/Alpha%20Link/versions/0.9.1/media/bridge/dashboard.png)](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.9.1/media/README.md)

### [04 / Printable hardware](https://github.com/ProtoModder/ToyBox-Riot/blob/main/3D%20Models/README.md)

Check the mounting holes, connector clearance and insert style. A bracket that fits does not prove that the wiring or firmware matches.

**Different layout?** [Open an issue](https://github.com/ProtoModder/ToyBox-Riot/issues) with the board markings, display type and location of any separate Wi-Fi module. Cover serial numbers and remove network details from photos.

## At the bench

- [Before you start](Introduction): identify your hardware and plan how to put it back.
- [Hardware modifications](hardware%E2%80%90modifications): board mounts, mechanical work and prototypes.
- [EEPROM and Klipper reference](eeprom%E2%80%90and%E2%80%90klipper%E2%80%90settings) and [Stock slicer settings](stock%E2%80%90slicer%E2%80%90settings): compare settings before making changes.
- [Frequently asked questions](faqs): compatibility, recovery and support.

## Project notes

[Build log](Completed%E2%80%90Task) · [Roadmap](to%E2%80%90do%E2%80%90list) · [Contribute a test result](https://github.com/ProtoModder/ToyBox-Riot/blob/main/CONTRIBUTING.md)

An independent ProtoModder project. Not affiliated with Toybox Labs.
