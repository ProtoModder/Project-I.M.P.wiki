**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Jailbreak mod: OctoPrint on a Raspberry Pi

`01 / Jailbreak` · Keep the factory controller. **No printer firmware changes or flashing are required.** OctoPrint runs on the Pi Zero 2 and sends G-code over USB.

> **Preliminary build.** The goal is to keep the factory controls while adding local printing from OrcaSlicer. Switching between the two paths still needs testing. **Do not let two hosts drive the printer at once.**

## Identify your hardware

Disconnect power before opening the printer. Look for a basic ("dumb") LCD and a **separate ESP Wi-Fi module beside the factory controller**. The original build used a VET6 board. With that layout, both GD32F303VET6 and STM32F303VET6 are expected to work for this mod. Testing on both chips has not been confirmed.

The printer generation is unconfirmed. A V1 label or chip suffix alone is insufficient. If the ESP32 is on the touchscreen board and the motion controller is an HC32F460, stop here and see [03 / Alpha Link](firmware%E2%80%90guides#alpha-link). If you can’t locate the module, [check the layout](Home) before proceeding.

[Compare the separate ESP12F board and controller photos](Tuorum-hardware-reference). The legacy Wi-Fi module used an MKS serial connection. The Pi in this guide uses the controller’s USB interface.

## What you’ll need

### Hardware requirements

- **Pi Zero 2** and a microSD card for OctoPi.
- **Jail Break Controller Adapter:** 8 M3×4×5 heat-set nuts, 4 M3 screws and 4 OEM screws.
- **Wi-Fi Spacer and Pi Wi-Fi Adapter:** 8 M2.5 screws and 4 brass M3 standoffs.
- **USB data connection:** the original list specifies a right-angle USB-B to USB-C adapter. A bare Pi Zero 2 W has a micro-USB data port. Check both ends, the full adapter chain and USB host mode before buying parts.
- **Power:** the Pi draws 5 V from the printer, not through the USB data cable. Read the power checks below before connecting it.

Compare your parts with the [adapter catalog](https://github.com/ProtoModder/ToyBox-Riot/blob/main/3D%20Models/README.md). The names in the build notes do not necessarily match the filenames. Check the mounting pattern and clearance rather than assuming a part fits.

### Software requirements

Use OctoPrint on the Pi and OrcaSlicer to generate G-code for your Toybox Alpha. The [OrcaSlicer notes](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/readme.md#orcaslicer) cover the start and end G-code. Those snippets are not a complete printer profile.

## Key notes

**USB carries data, not power for the Pi.** The original build notes describe two ways to get power from the printer: 5 V and ground at the board’s UART header, or a buck converter fed by the printer’s power input. The header pins mentioned here are for power, not a UART data link. UART alone did not provide full communication in this build.

Before wiring, verify the board pinout, connector orientation, voltage, polarity and available current for your particular hardware. Check that your USB connection cannot feed power back into either board. If you cannot verify the supply or the pinout, do not connect the Pi.

## Installation steps

### 1. Hardware setup

1. Disconnect power. Photograph and label the original connections. Keep the stock hardware together.
2. Remove the four OEM spacers from the mainboard and Wi-Fi module. The controller adapter moves the factory board back 10 mm for front connector clearance.
3. Fit the controller adapter, Wi-Fi spacer and Pi Wi-Fi adapter. Check that the mounting screws clear both boards and that no cable is pinched.

### 2. OctoPrint setup

1. Write the OctoPi image to the **Raspberry Pi’s microSD card only**. This installs OctoPrint on the Pi, not on the printer.
2. Configure OctoPrint for the Toybox Alpha and the USB data connection. Check the printer dimensions and motion limits against your machine.

### 3. Pi Zero installation

1. With power disconnected, secure the Pi Zero 2 to its printed mount. Connect the verified power supply and run the USB data cable from the Pi’s host adapter to the factory board’s USB-B port.
2. Inspect the wiring and clearance before applying power. Confirm that OctoPrint recognizes the printer before sending any commands.

### 4. Slicer configuration

Set up OrcaSlicer for your machine. Slice a known test part and review the toolpath, temperatures and start/end G-code before sending it through OctoPrint. Keep the factory control path idle.

## What to verify

Test each control path separately. Finish the OctoPrint job, disconnect OctoPrint and restart the printer. Record whether the factory controls work **after the restart**. This check does not establish that you can switch hosts without restarting. Never switch hosts during a print.

## Support & community

[Share a build report](https://github.com/ProtoModder/ToyBox-Riot/issues) with your board revision, display layout and the steps you tested. [Return to the field manual](Home).

## Update logs

- **2024-12-21:** Created the Jailbreak page, added controller adapter and board relocation steps, and noted plans to share adapters and spacers in the 3D Models repository.

Parts of the original documentation were written with help from ChatGPT.
