**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Frequently asked questions

## Can I keep using the Toybox app?

The [Jailbreak project](Toybox-Alpha-Jail-Break-Mod) aims to keep the factory controls. Switching between hosts still needs testing. The SKR Pico conversion uses Klipper. [Alpha Link](firmware%E2%80%90guides#alpha-link) replaces the ESP32 display application, and its local workflow has no verified Toybox app integration.

## Can I choose Toybox Cloud or a local service?

Alpha Link 0.9.1 has no selector. We built a service emulator and a virtual printer for local tests. A choice between **Toybox Cloud** and **Local Service** remains subject to legal review and technical testing. See [Emulator research](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/emulators.md).

## Does OrcaSlicer need the Bridge?

**No, for direct uploads to a ready printer SD card.** Since 0.7.0, the Alpha Moon preset sends the file to the ESP32 and the printer stores it. The Alpha Link preset uses the laptop library and requires the Bridge. The Bridge also hosts the web dashboard. [Compare the three diagrams](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/moonraker.md#how-the-transfer-path-changed) · [Compare presets](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/moonraker.md#which-connection-does-what).

## Does Alpha Link run Moonraker or Klipper?

Alpha Link implements a [Moonraker-compatible file API in Rust](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/moonraker.md) on the ESP32. OrcaSlicer can use the Moonraker host type for discovery and file transfer. The factory motion firmware stays on the HC32F460. The original laptop Bridge used an OctoPrint-compatible receiver.

## What does the Bridge show?

The [13 Bridge UI screens](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.9.1/media/README.md) cover the dashboard, file library, layer viewer, macro editor, themes and diagnostics. The examples use simulated readings. Saving or syncing a macro does not execute it.

## Is Alpha Link available to install?

**No.** The [Alpha Link archive](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/README.md) documents 20 experimental versions built and compiled with AI assistance. There is no public loader. The 0.8.2 test ended with an [operator-confirmed false alarm during shutdown](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md). In a [separate 0.8.6 test](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md#follow-up-tests), the controller reported zero drive on two rechecks. Physical heater power cutoff remains unverified. The [factory files](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Toybox%20Alpha%20-%20ESP32%20and%20HC32F460/README.md) contain extracted ESP32 applications and a controller settings report. They cannot restore the entire printer.

## Which hardware has run Klipper?

The project tested a Pi Zero 2 and SKR Pico communicating over UART. The [sample configuration](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Klipper%20Config/printer.cfg) needs additional host files and a transport check. See the [software notes](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/readme.md) before using it. It does not establish support for the factory board. The Marlin notes describe a different test on a GD32F303VET6. Check your chip marking before comparing boards.

## Can I undo the conversion?

Keep your original electronics, screws and wiring intact, and photograph the connections. Don't assume you can download or reflash the factory image. Physical changes may be difficult to reverse and may affect warranty coverage.

## What does local slicing buy me?

You can inspect the toolpath and change supports, layer height and speed before sending a print. You also take responsibility for motion limits, temperatures and start/end G-code. Compare them with the [factory settings](stock%E2%80%90slicer%E2%80%90settings) before printing.

## Is this a beginner kit?

No. Expect to identify connectors, check wiring and troubleshoot a printer. Read [the preparation notes](Introduction) before dismantling anything. A matching bracket doesn't mean the electronics match.

## Where can I get help?

[Open an issue](https://github.com/ProtoModder/ToyBox-Riot/issues) with your board revision, build route and symptoms. Follow the [reporting guide](https://github.com/ProtoModder/ToyBox-Riot/blob/main/CONTRIBUTING.md). ToyBox-Riot is independent of Toybox Labs.
