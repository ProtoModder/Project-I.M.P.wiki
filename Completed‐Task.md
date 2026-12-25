**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Build log

The original Alpha build used a BIGTREETECH SKR Pico and a Pi Zero 2. These notes record that machine, not a guarantee for every board revision.

## BTT SKR Pico and Pi Zero 2 deployment

The SKR Pico replaced the factory controller. The Pi Zero 2 ran the Klipper host software.

## Basic mechanical modifications

The early changes focused on print quality, frame stability and heat dissipation. See the [hardware notes](hardware%E2%80%90modifications) for the fan and gantry work.

## Preliminary firmware exploration

The original build notes report motion control and input shaping with Klipper on the replacement hardware. This test did not establish Klipper support on the stock controller.

## Repository initialization

The first project files included setup notes, configuration files and reference images.

## UART configuration

The Pi Zero 2 used UART to communicate with the SKR Pico. Check the [controller notes](firmware%E2%80%90guides#replacement-board-skr-pico) before using the sample configuration.

### What’s next?

[Roadmap](to%E2%80%90do%E2%80%90list) · [Return to the field manual](Home)
