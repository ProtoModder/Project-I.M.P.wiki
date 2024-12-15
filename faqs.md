# ❓ **Frequently Asked Questions (FAQ)**

---

## 🔄 **General Questions**

### ❓ What is **Project: Imp**?  
**Project: Imp** is an open-source initiative aimed at modifying and enhancing the Toybox Alpha V1 3D Printer. These mods are designed to improve the printer's performance, reliability, and versatility.

### ❓ What does this project aim to achieve?  
The goal of **Project: Imp** is to transform the Toybox Alpha V1 into a fully customizable, high-performance platform, turning it into a modders’ haven for 3D printing enthusiasts.

---

## ⚙️ **Modifications and Compatibility**

### ❓ Will these mods work with the Toybox Labs ecosystem?  
No. These modifications remove compatibility with the Toybox Labs ecosystem, including their proprietary cloud slicer and mobile app integration. You will need to switch to an independent slicer (e.g., Cura, PrusaSlicer, or OrcaSlicer) and manage prints locally or via an alternative system like Klipper’s web interface.

### ❓ Can I revert back to the original Toybox setup?  
If you’re swapping out the hardware entirely (e.g., using an SKR Pico), you can preserve the ability to revert by saving the original components. To revert:
1. Remove the modified hardware and firmware.
2. Reinstall the stock hardware and components.  

Note: Toybox Labs does not make the stock firmware easily accessible for independent reflashing. Retaining the original hardware is the easiest way to ensure reversibility.

---

## 🔧 **Technical Questions**

### ❓ Do I need advanced knowledge to perform these mods?  
Yes. These modifications are intended for experienced users who are comfortable with 3D printer hardware, firmware, and troubleshooting. Proceed with caution if you're not familiar with these areas.

### ❓ Will these mods void my warranty?  
Yes. Any modifications performed as part of **Project: Imp** will likely void the manufacturer’s warranty. Proceed at your own discretion.

### ❓ What boards and firmware are compatible with these mods?  
- **Boards**: BTT SKR Pico, MKS Robin Nano v1.1 (stock board).  
- **Firmware**: Klipper is tested and recommended. Marlin is under investigation and currently untested.

### ❓ Can I reflash the stock firmware if needed?  
Toybox Labs does not make it easy to obtain the stock firmware for independent reflashing. If you lose the original firmware and have replaced the stock hardware, reverting to the original Toybox setup will require reinstalling the saved OEM hardware components.

---

## 📂 **Usage and Community Support**

### ❓ How do I start using the modified printer?  
After applying the modifications, you will:
1. Install an independent slicer like Cura or OrcaSlicer.
2. Configure the slicer to match the updated printer settings.
3. Use a new printing workflow, such as managing G-code locally or through Klipper’s web interface.

### ❓ Where can I find support for these mods?  
Support is community-driven. You can:
- Check the [GitHub Discussions](https://github.com/ProtoModder/Project-Imp/discussions) for help.
- Open an issue or pull request if you encounter bugs or have suggestions.

---

## ⚠️ **Important Notes**

- These modifications significantly alter the printer’s original functionality.  
- Retain the original hardware if you want the option to revert back to the Toybox Labs ecosystem.  
- Toybox Labs firmware is not easily accessible for reflashing; consider this before proceeding.  
- Proceed with caution and ensure you understand the risks involved before attempting these mods.

---

Have more questions? Feel free to open a [discussion](https://github.com/ProtoModder/Project-Imp/discussions) or submit an issue on the GitHub repository. 🚀
