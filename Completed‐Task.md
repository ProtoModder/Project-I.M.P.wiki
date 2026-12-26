**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Build log

These records cover two separate Toybox Alpha configurations. Identify the [controller and display layout](Home) before comparing test results.

## Alpha Link on the ESP32 touchscreen

The [Alpha Link test unit](firmware%E2%80%90guides#alpha-link) kept its HC32F460 motion controller. Twenty [experimental versions](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/README.md) document touch input, local file transfers, SD storage and live telemetry. Version 0.8.2 produced a partial physical print. Pause and resume worked, and the operator canceled at 5%. The [shutdown warning](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md) was a false positive, confirmed by the operator during a physical check. In a [separate 0.8.6 test](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md#follow-up-tests), the controller reported zero drive on two rechecks. Physical heater power cutoff remains unverified. The archive now includes [13 Bridge UI screens](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.9.1/media/README.md) and the 0.9.1 Home all change. The software is not ready for use and has no public loader.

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
