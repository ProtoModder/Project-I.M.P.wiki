**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Jailbreak mod: OctoPrint on a Raspberry Pi

**Jailbreak mod (OctoPrint piggyback):** OctoPrint runs on a Raspberry Pi. No printer firmware changes or flashing are required.

**Hardware:** Look for a basic (“dumb”) LCD and a separate ESP Wi-Fi module beside the factory controller. The original build used a VET6 board. With that layout, both GD32F303VET6 and STM32F303VET6 are expected to work, but testing on both chips has not been confirmed.

The printer generation is unconfirmed. Do not rely on a V1 label or the chip marking alone. If you have a smart LCD, this guide does not establish compatibility. Check the board pinout before wiring.

> **Preliminary build.** The goal is to keep the factory controls while adding local G-code from OrcaSlicer through OctoPrint. Switching between the two paths still needs testing. Do not let two hosts drive the printer at once.

The original parts list mentions USB-C. A bare Pi Zero 2 W has a micro-USB data port. Verify the actual adapter chain and USB host mode before buying parts. Check connector orientation, supply voltage and available current before connecting the Pi. Disconnect power before wiring. See the [adapter catalog](https://github.com/ProtoModder/ToyBox-Riot/blob/main/3D%20Models/README.md).

## What You’ll Need

### Hardware Requirements

| **Component**                  | **Details**                                                                                          |
|--------------------------------|------------------------------------------------------------------------------------------------------|
| **Pi Zero 2**                  | Recommended for compact integration.                                                                |
| **Jail Break Controller Adapter** | Requires: <ul><li>8x M3x4x5 heat set nuts</li><li>4x M3 screws</li><li>4 OEM screws.</li></ul> *(Available in the 3D Models Repository)* |
| **Right-angle USB B to USB C Adapter** | Original build reference only. Check both ends and host mode as noted above. |
| **Wi-Fi Spacer** and **Pi Wi-Fi Adapter** | Requires: <ul><li>8x M2.5 screws</li><li>4 brass M3 standoffs</li></ul> *(Available in the 3D Models Repository)* |
| **Power Modifications**        | Spliced **5V and Ground connections** from the board or a **buck converter** for power.             |

> 📝 *The **Jail Break Controller Adapter**, **Wi-Fi Spacer**, and **Pi Wi-Fi Adapter** will be available in the **3D Models Repository** for download.*

### Software Requirements

- **OctoPrint:** Install on the Pi Zero 2.
- **OrcaSlicer:** Configure for generating G-code compatible with the Toybox Alpha.

---

## Key Notes

- **Power Supply:**
   - USB power is **not an option**. Use:
     - **UART pins** for 5V and Ground, or
     - A **buck converter** directly from the printer's power input.

- **Data Connection:**
   - UART is insufficient for full communication. Connect the **OEM board** to the **Pi Zero 2** via a **Right-angle USB B to USB C Adapter**.

- **Board Reconfiguration:**
   - **Remove the 4 OEM spacers** from the mainboard and Wi-Fi module.
   - Use the **Jail Break Controller Adapter** to push the OEM board **10mm back**, creating space for the front connector.

- **Wi-Fi Modifications:**
   - Install the **Wi-Fi Spacer** and **Pi Wi-Fi Adapter**.
   - Secure with **8 M2.5 screws** and **4 brass M3 standoffs**.

---

## Installation Steps

### 1. Hardware Setup

1. **Prepare Components:**
   - Connect the OEM USB B port to the **Pi Zero 2** using the adapter.
   - Splice **5V and Ground connections** from the UART pins or a buck converter.

2. **Reconfigure Boards:**
   - Remove OEM spacers and reposition boards using the **Jail Break Controller Adapter** and **Wi-Fi Spacer**.

---

### 2. OctoPrint Setup

1. Write the OctoPi image to the Raspberry Pi’s microSD card. This installs OctoPrint on the Pi, not on the printer.
2. Configure the software for the **Toybox Alpha** via USB.

---

### 3. Pi Zero Installation

1. Mount the **Pi Zero 2** using the printed brackets.
2. Test connections and ensure the printer is recognized.

---

### 4. Slicer Configuration

1. Set up **OrcaSlicer** to generate compatible G-code.
2. Test slicing and sending files through **OctoPrint**.

---

## What to verify

Test each control path separately. Record whether the factory controls still work after disconnecting OctoPrint and restarting the printer.

## Support & Community

[Share a build report](https://github.com/ProtoModder/ToyBox-Riot/issues) with your board revision and the steps you tested.

---

## Update Logs

| **Date**       | **Change**                                                                         |
|----------------|------------------------------------------------------------------------------------|
| **2024-12-21** | Initial Wiki Page created for Jailbreak Mod.                                       |
| **2024-12-21** | Added details about **Jail Break Controller Adapter** and reconfiguration steps.   |
| **2024-12-21** | Noted that adapter boards and spacers will be available in the **3D Models Repository**. |

---

> 🤖 *Parts of this documentation were generated with the help of ChatGPT to ensure clarity and consistency.*