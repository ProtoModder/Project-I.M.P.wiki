## ⚙️ **Firmware Guides**

This page provides detailed instructions for setting up, configuring, and optimizing firmware for the Toybox Alpha V1 as part of **Project: I.M.P**. Klipper has been tested successfully, while Marlin is currently untested.

---

## 🚀 **Klipper Firmware Setup**
*Successfully tested with SKR Pico and Pi Zero 2.*

### 🔧 **Steps to Install Klipper**
1. 🖥️ **Install Klipper** on the **Pi Zero 2**:
   - Follow the official [Klipper installation guide](https://www.klipper3d.org/Installation.html).
   - Ensure connectivity with the SKR Pico via UART.

2. 🔌 **Flash the SKR Pico**:
   - Download the precompiled firmware binary from the [Klipper repository](https://github.com/bigtreetech/SKR-Pico/blob/master/Klipper/README.md).
   - Flash the firmware to the SKR Pico using a USB connection.

3. 🛠️ **Edit `printer.cfg`**:
   - Use the provided `printer.cfg` file from the [repository](https://github.com/ProtoModder/Project-I.M.P) as a starting point.
   - Configure settings for:
     - Stepper motor pins.
     - Endstops.
     - PID tuning values.

4. ✅ **Test and Calibrate**:
   - Run `G28` to home the axes and verify movement.
   - Use Klipper’s calibration tools to fine-tune parameters.

---

## ⚙️ **Marlin Firmware Setup**
*Note: Marlin firmware is currently untested on the Toybox Alpha V1. Based on initial research, the printer likely uses the MKS Robin Nano v1.1 board. Users will also require the [MKS TFT repository](https://github.com/makerbase-mks).*

### 🔧 **Steps to Set Up Marlin**
1. 📥 **Download Marlin Firmware**:
   - Clone the latest Marlin repository:  
     ```bash
     git clone https://github.com/MarlinFirmware/Marlin.git
     ```

2. 🛠️ **Configuration Files**:
   - Set up the `Configuration.h` and `Configuration_adv.h` files with parameters suited to the MKS Robin Nano v1.1.  

3. 🔌 **Flash Firmware**:
   - Use the appropriate tools to compile and flash the firmware to the board.

4. 🧪 **Test**:
   - Perform initial tests for movement and functionality.
---
## **Resources**

Here are the repositories being used for this project:

- [MKS-Robin-Nano-V1.X](https://github.com/ProtoModder/MKS-Robin-Nano-V1.X): For Marlin firmware on the stock board.
- [MKS-TFT24-Firmware](https://github.com/ProtoModder/MKS-TFT24-Firmware): For the OEM screen firmware.
- [MKS-TFT-Hardware](https://github.com/ProtoModder/MKS-TFT-Hardware): Related to the TFT hardware.
- [MKS-TFT](https://github.com/ProtoModder/MKS-TFT): General repository for MKS TFT resources.
---

---

## 🔄 **Future Exploration**
- Validate Marlin firmware on the MKS Robin Nano v1.1.
- Test compatibility with the MKS TFT interface.

---
