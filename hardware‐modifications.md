**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Hardware modifications

`04 / Printable hardware` · The [parts catalog](https://github.com/ProtoModder/ToyBox-Riot/blob/main/3D%20Models/README.md) has the 3MF files and photos of the installed adapters. **Check the mounting holes, fasteners and connector clearance before printing.** Physical fit does not establish wiring or firmware compatibility.

Disconnect power before opening the printer. Photograph the connectors and keep the original parts. [Before you start](Introduction) covers what to save.

## Identifying original parts

Compare the [front fan](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/Front-Cooling-Fan.jpg) and [part cooling fan](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/Part-Cooling-Fan.jpg) with the photos of your own machine. Tuorum’s [repair notes](https://github.com/tuorum/Toybox-3D-Printer-Info/wiki/My-Hardware-Mods) describe the heat break, heatsink and hotend connectors on one printer. They also document a **power and ground mismatch at the replacement Robin Nano v1.2 Wi-Fi header**. Identify the [controller and radio](Tuorum-hardware-reference) before reusing any harness.

## Current modifications

### BTT SKR Pico and Pi Zero 2 deployment

The [Klipper build](firmware%E2%80%90guides#replacement-board-skr-pico) replaced the factory controller with an SKR Pico and used a Pi Zero 2 as the host. The [Jailbreak build](Toybox-Alpha-Jail-Break-Mod) keeps the original controller. Both use a Pi, but the controller mounts and connections differ.

### UART configuration

The Pi Zero 2 communicated with the SKR Pico over UART. The [sample configuration](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Klipper%20Config/printer.cfg) uses `/dev/ttyAMA0`. That is separate from the USB data connection in the Jailbreak mod.

### 3D-printed adapters

Use the Pi Zero mount for the host and match the controller mount to your board. Choose the heat-set version only if you plan to use inserts. Check the [project files](https://github.com/ProtoModder/ToyBox-Riot) against the hardware on your bench.

## Mechanical upgrades

### Improved print cooling

The builder upgraded the cooling fan for use with high-flow nozzles. The builder checked for consistent extrusion. The notes don’t give a measured flow rate.

### Gantry reinforcement

The build notes report less vibration and improved dimensional accuracy after reinforcing the frame. They do not give a before-and-after measurement.

### Heated bed prototyping

The heated bed experiments include a silicone heater pad with insulation. Power requirements are still under evaluation. Don’t assume the stock supply or wiring can handle the added load.

## Planned hardware upgrades

- **Z-axis belt drive:** investigate replacing the lead screw with a belt drive for faster layer changes.
- **High-temperature extrusion:** evaluate a hotend for materials such as ABS and nylon.
- **Enclosure:** explore a modular enclosure with lighting and airflow control.

## Contribute your mods

[Report a fit issue](https://github.com/ProtoModder/ToyBox-Riot/issues) or [contribute measurements](https://github.com/ProtoModder/ToyBox-Riot/blob/main/CONTRIBUTING.md). Include the part filename and the measured difference in millimetres.

[Return to the field manual](Home) · [Build log](Completed%E2%80%90Task)
