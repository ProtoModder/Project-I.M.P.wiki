# ❓ **Frequently Asked Questions (FAQ)**

---

## 🔄 **General Questions**

### ❓ What is **Project: I.M.P**?  
**Project: I.M.P** (*Initial Modding Platform*) is an open-source initiative focused on modifying and enhancing the Toybox Alpha V1 3D Printer. These mods aim to improve the printer's performance, reliability, and versatility, turning it into a modders’ haven for 3D printing enthusiasts.

> **Important:** **Project: I.M.P** is **not affiliated with Toybox Labs** or its proprietary ecosystem.

### ❓ What does this project aim to achieve?  
The goal of **Project: I.M.P** is to unlock the full potential of the Toybox Alpha V1, creating a fully customizable, high-performance platform that empowers users to take complete control of their 3D printing experience.

---

## ⚙️ **Modifications and Compatibility**

### ❓ Will these mods work with the Toybox Labs ecosystem?  
The **Jailbreak Mod** is the **only modification** that retains compatibility with the Toybox Labs ecosystem. It makes the OEM slicing system optional rather than mandatory, enabling users to:  
- Seamlessly switch between the Toybox Labs cloud slicer and third-party slicers like **OrcaSlicer**.  
- Enjoy advanced print settings and file management through platforms like **OctoPrint**.  

All other modifications will remove compatibility with the OEM ecosystem, requiring the use of independent slicers and local file management.

### ❓ Can I revert back to the original Toybox setup?  
Yes, especially if you keep the original hardware intact.  
- For the **Jailbreak Mod**, no permanent changes are made, so you can revert by removing the modifications.  
- For hardware swaps (e.g., replacing the stock board with an SKR Pico), save the OEM components for a full restoration.  

**Important:** Toybox Labs does not provide easy access to the stock firmware for reflashing, so keeping the original hardware is the simplest way to revert.

---

## 🔧 **Technical Questions**

### ❓ Do I need advanced knowledge to perform these mods?  
Yes. These modifications are intended for experienced users familiar with 3D printer hardware, firmware, and troubleshooting. If you’re new to these areas, proceed with caution and consider seeking assistance from the community.

### ❓ Will these mods void my warranty?  
Yes. Any modifications performed as part of **Project: I.M.P** will likely void the manufacturer’s warranty. Make sure you’re comfortable with this before proceeding.

### ❓ What boards and firmware are compatible with these mods?  
- **Boards:** BTT SKR Pico, MKS Robin Nano v1.1 (stock board).  
- **Firmware:** Klipper is highly recommended and extensively tested. Marlin is under investigation but currently untested.  

### ❓ Can I reflash the stock firmware if needed?  
Toybox Labs does not make the stock firmware readily available for reflashing. If you lose access to the original firmware, reinstalling the saved OEM hardware is the only way to revert the printer to its original state.
### ❓ Why should I move away from the Toybox Labs cloud slicer?

While the Toybox Labs cloud slicer provides simplicity, it comes with several limitations that may hinder advanced printing or customization. Here are some reasons why moving to third-party slicers and independent workflows is beneficial:

#### 🚀 **Advantages of Leaving the Cloud Slicer**:
1. **Full Control Over Print Settings**:  
   With slicers like **OrcaSlicer**, **PrusaSlicer**, or **Cura**, you gain complete control over settings such as:
   - Layer height.
   - Print speeds.
   - Retraction settings.
   - Custom start and end G-code.

2. **Improved Print Quality**:  
   Advanced slicers offer features like:
   - Adaptive layer heights for better detail.  
   - Pressure advance for precise extrusion control.  
   - Input shaping to reduce vibrations and improve surface finish (post-Klipper).

3. **No File Size or Complexity Limits**:  
   The Toybox cloud slicer is limited in handling complex or large files. Third-party slicers can process detailed models without such constraints.

4. **Offline Printing**:  
   Avoid dependency on internet connectivity by managing your prints locally with tools like **OctoPrint**. This ensures reliability and data security.

5. **Access to Advanced Features**:  
   Independent slicers enable access to advanced features like:
   - Multi-material printing.  
   - Custom infill patterns.  
   - Better support structures tailored to your prints.

6. **Freedom from a Closed Ecosystem**:  
   The Toybox Labs cloud slicer is a closed system that restricts how you interact with your printer. With third-party tools, you have the freedom to experiment, modify, and optimize every aspect of your workflow.

#### 🤔 **Why Keep the Toybox Cloud Slicer as an Option?**
For users who prefer simplicity, the **Jailbreak Mod** allows dual usage. You can retain access to the cloud slicer for quick, pre-sliced prints while unlocking the flexibility of third-party tools. This ensures you’re not locked into one ecosystem and can switch based on your needs.

#### 💡 **Bottom Line**:
Leaving the Toybox Labs cloud slicer isn't about abandoning convenience—it's about gaining flexibility, control, and the ability to push your 3D printer beyond its stock capabilities. If you're ready to unlock your printer's potential, this is the way forward.

---

## 📂 **Usage and Community Support**

### ❓ How do I start using the modified printer?  
After applying the **Jailbreak Mod**, you will:  
1. Switch between the Toybox Labs ecosystem and third-party slicers like Cura, OrcaSlicer, or PrusaSlicer.  
2. Configure slicer profiles for advanced print settings.  
3. Use enhanced workflows, such as managing G-code files via **OctoPrint**, while retaining the option to use the OEM setup.  

For other mods, the workflow will involve transitioning fully to independent slicers and platforms.

### ❓ Where can I find support for these mods?  
Join the **[ToyBox 3D Printer Modders Guild on Discord](https://discord.gg/MRNPytp6)**!  
This is the best place to:  
- Connect with other enthusiasts.  
- Ask questions about mods and configurations.  
- Share your progress and troubleshoot issues.  

---

## ⚠️ **Important Notes**

- **The Jailbreak Mod offers dual usage.** You can switch between the OEM Toybox ecosystem and custom slicer workflows.  
- **Other modifications will fully disconnect the printer from the Toybox Labs ecosystem.**  
- **Project: I.M.P is not affiliated with Toybox Labs.** All modifications are independent and community-driven.  
- Retain the original hardware if you wish to revert to the OEM setup in the future.  
- Toybox Labs firmware is not easily accessible for independent reflashing, so plan accordingly.  
- Proceed with caution and understand the risks involved before attempting any modifications.  

---

Have more questions? Join the **[ToyBox 3D Printer Modders Guild on Discord](https://discord.gg/MRNPytp6)** or submit an [issue](https://github.com/ProtoModder/Project-I.M.P/issues) on the GitHub repository. 🚀
