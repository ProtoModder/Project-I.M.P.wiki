# 📖 **Jailbreaking the Toybox Alpha** *(Preliminary Guide)*

> 🚧 **This is a preliminary guide. More detailed instructions, along with pictures, will be added soon.**

---

## **Introduction**  
The Jailbreak Mod transforms your Toybox Alpha by making the Toybox Labs cloud slicing system optional. By integrating a **Pi Zero 2** running **OctoPrint**, you gain the flexibility to switch seamlessly between the stock ecosystem and third-party slicers like **OrcaSlicer**. This upgrade unlocks advanced functionality while retaining all OEM features, offering the best of both worlds.

At **Project: Imp**, our goal is to empower users by breaking barriers and providing innovative solutions for customization and optimization.

---

## 🛠️ **What You’ll Need**

### **Hardware Requirements**
| **Component**                  | **Details**                                                                                          |
|--------------------------------|------------------------------------------------------------------------------------------------------|
| **Pi Zero 2**                  | Recommended for compact integration.                                                                |
| **Jail Break Controller Adapter** | Requires: <ul><li>8x M3x4x5 heat set nuts</li><li>4x M3 screws</li><li>4 OEM screws.</li></ul> *(Available in the 3D Models Repository)* |
| **Right-angle USB B to USB C Adapter** | Required for data connection to the OEM board. A right-angle **Micro USB** adapter is unavailable. |
| **Wi-Fi Spacer** and **Pi Wi-Fi Adapter** | Requires: <ul><li>8x M2.5 screws</li><li>4 brass M3 standoffs</li></ul> *(Available in the 3D Models Repository)* |
| **Power Modifications**        | Spliced **5V and Ground connections** from the board or a **buck converter** for power.             |

> 📝 *The **Jail Break Controller Adapter**, **Wi-Fi Spacer**, and **Pi Wi-Fi Adapter** will be available in the **3D Models Repository** for download.*

### **Software Requirements**
- **OctoPrint:** Install on the Pi Zero 2.  
- **OrcaSlicer:** Configure for generating G-code compatible with the Toybox Alpha.  

---

## 💡 **Key Notes**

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

## 🛠️ **Installation Steps**

### **1. Hardware Setup**
1. **Prepare Components:**  
   - Connect the OEM USB B port to the **Pi Zero 2** using the adapter.  
   - Splice **5V and Ground connections** from the UART pins or a buck converter.

2. **Reconfigure Boards:**  
   - Remove OEM spacers and reposition boards using the **Jail Break Controller Adapter** and **Wi-Fi Spacer**.

---

### **2. OctoPrint Setup**
1. Flash **OctoPrint** onto a microSD card.  
2. Configure the software for the **Toybox Alpha** via USB.  

---

### **3. Pi Zero Installation**
1. Mount the **Pi Zero 2** using the printed brackets.  
2. Test connections and ensure the printer is recognized.  

---

### **4. Slicer Configuration**
1. Set up **OrcaSlicer** to generate compatible G-code.  
2. Test slicing and sending files through **OctoPrint**.

---

## 📊 **Capabilities After Jailbreaking**
| **Feature**                    | **Description**                                                                                      |
|--------------------------------|------------------------------------------------------------------------------------------------------|
| **Advanced Slicer Support**    | Full compatibility with **OrcaSlicer** and other third-party slicers.                               |
| **EEPROM Access**              | Enable M500 commands for tweaking printer parameters.                                                |
| **Remote Monitoring**          | Manage and monitor prints via OctoPrint’s dashboard.                                                |
| **OEM Compatibility Retained** | Seamless switching between OEM and third-party systems.                                              |

---

## 💡 **Tips**
- **Testing Connection:** Before installing OctoPrint, ensure the USB data line is properly connected.  
- **Power Stability:** If using a buck converter, verify voltage output with a multimeter to avoid overloading components.

---

## 📂 **Notes on 3D Models Repository**
- The following printable components will be uploaded to the **3D Models Repository**:  
   - **Jail Break Controller Adapter**  
   - **Wi-Fi Spacer**  
   - **Pi Wi-Fi Adapter**  
- Verify availability before proceeding with the installation steps.  

---

## 🤝 **Support & Community**
For questions, troubleshooting, or sharing your success, join the **Toybox Alpha Modders Guild Discord**:  
👉 [Join Here](https://discord.gg/MRNPytp6)  

---

## 📝 **Update Logs**
| **Date**       | **Change**                                                                         |
|----------------|------------------------------------------------------------------------------------|
| **2024-12-21** | Initial Wiki Page created for Jailbreak Mod.                                       |
| **2024-12-21** | Added details about **Jail Break Controller Adapter** and reconfiguration steps.   |
| **2024-12-21** | Noted that adapter boards and spacers will be available in the **3D Models Repository**. |

---

> 🤖 *Parts of this documentation were generated with the help of ChatGPT to ensure clarity and consistency.*  

> 📸 **Pictures and additional detailed steps coming soon. Stay tuned!**

---

Let me know if this structure meets your expectations or if you'd like additional refinements! 🚀
