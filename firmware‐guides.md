**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Firmware and controller choices

<a name="03--smart-lcd-firmware"></a>
<a name="alpha-link"></a>

## 03 / Alpha Link

> **Research only.** Alpha Link was built and compiled with AI assistance. There is no public loader. It is not ready for use.

### Identify the hardware

On the tested Toybox Alpha, the **ESP32 module sits on the touchscreen board**. Check for the display PCB marking `C-00072-X-X-15`, an ESP32-WROOM-32-series module and a separate **HC32F460** motion controller. The model name alone cannot establish compatibility.

| What you see | Project | What changes |
|---|---|---|
| ESP32 on the touchscreen board, separate HC32F460 | [Alpha Link](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/README.md) | The ESP32 runs experimental display firmware. The HC32F460 keeps its factory firmware. |
| Basic LCD and a separate ESP Wi-Fi module beside the controller | [Jailbreak](Toybox-Alpha-Jail-Break-Mod) | A Raspberry Pi runs OctoPrint with the factory electronics. |
| SKR Pico in place of the factory controller | [Klipper](#replacement-board-skr-pico) | A replacement motion board works with a Pi host. |

### What the team verified

The [20 versions](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/README.md#version-archive) trace the work from a local handshake through touch calibration, browser Wi-Fi setup, direct file uploads, SD storage and controller telemetry. Uploads stored files. Starting the single reviewed cube required a separate action on the touchscreen.

During the [0.8.2 trial](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.8.2/README.md), the operator confirmed physical printing, paused, resumed and canceled at 5%. The heater target returned to zero and the measured temperature fell. The operator physically checked the printer and confirmed the warning was a false positive. The timing of the immediate drive check is the likely cause. The original log did not record heater drive or confirm thermal runaway. [Read the incident timeline](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md).

### What the factory files contain

In a [separate 0.8.6 test](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md#follow-up-tests), the controller reported zero drive on two rechecks. Physical heater power cutoff remains unverified.

### OrcaSlicer and Alpha Moon

**The Bridge is optional for direct SD uploads.** The Alpha Moon preset sends files straight to the ESP32 when the printer SD card is ready. The laptop review library and web dashboard still require the Bridge. [See all three upload diagrams](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/moonraker.md#how-the-transfer-path-changed).

We built [a small Rust implementation of the Moonraker file API](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/moonraker.md) for the ESP32. The 0.5.0 build left about 955 KiB in its application slot. Runtime memory for Wi-Fi and the touchscreen also mattered. Version 0.6.0 handled requests on the display while the laptop stored files. Version 0.7.0 moved storage to the display’s SD card. A successful upload did not start a print.

### Bridge UI and touchscreen controls

The [0.9.1 snapshot](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.9.1/README.md) pairs the Home all preview with the panel’s 5 mm clearance lift. See [13 Bridge UI screens](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.9.1/media/README.md) for the desktop and narrow layouts. The [macro editor](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/versions/0.9.0/README.md) stores sequences for local confirmation. The separate emulators are described in [Emulator research](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/emulators.md).

The [factory resources](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Toybox%20Alpha%20-%20ESP32%20and%20HC32F460/README.md) include three extracted ESP32 applications and a runtime settings report from the HC32F460. These files cannot restore an entire printer. The archive contains no HC32F460 firmware image and no Alpha Link installer.

## Replacement board: SKR Pico

`02 / Klipper` · The original Alpha build used Klipper on a BIGTREETECH SKR Pico V1.0 with a Raspberry Pi Zero 2 host. See the [build log](Completed%E2%80%90Task) and [software notes](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/readme.md) before using the sample.

1. Review [Klipper installation](https://www.klipper3d.org/Installation.html) and the [board documentation](https://github.com/bigtreetech/SKR-Pico). Match the firmware build to your board and intended transport.
2. The build log records UART and the sample uses `/dev/ttyAMA0`. Its USB header is generic. USB flashing does not select the runtime transport.
3. Supply `mainsail.cfg` and `macros.cfg` on your host. Verify the actual stepper, heater, sensor and endstop pins. Do not copy PID values blindly.
4. Follow the [Klipper checks](https://www.klipper3d.org/Config_checks.html) before homing or heating. Stop if a sensor or switch behaves unexpectedly.

## Factory board: research only

The [board photographs and identification notes](Tuorum-hardware-reference) distinguish tuorum’s original controller from a Robin Nano v1.2 fitted during a repair. Older ToyBox-Riot notes report a GD32F303VET6 test. The upstream chip descriptions differ, and the archived image has no verified build record tying it to your board. The SKR Pico conversion only demonstrates Klipper on the replacement controller.

Use the [three configuration comparisons](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/MKS_Robin_Nano_V1%20%28Tuorum%20Repo%29/README.md) to trace the settings. The [complete file index](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/files.md) includes the Marlin headers, ESP3D configuration, controller image and card research. Treat these as historical evidence. No verified stock-board flashing procedure is available here.

## Reference repositories

- [MKS-Robin-Nano-V1.X](https://github.com/ProtoModder/MKS-Robin-Nano-V1.X): Robin Nano reference material for Marlin research.
- [MKS-TFT24-Firmware](https://github.com/ProtoModder/MKS-TFT24-Firmware): MKS display firmware reference, not a ToyBox-Riot release.
- [MKS-TFT-Hardware](https://github.com/ProtoModder/MKS-TFT-Hardware): MKS display hardware reference.
- [MKS-TFT](https://github.com/ProtoModder/MKS-TFT): General MKS display resources.

[Identify your hardware](Home) · [Hardware modifications](hardware%E2%80%90modifications)
