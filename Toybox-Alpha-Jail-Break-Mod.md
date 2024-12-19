## **Jailbreaking the Toybox Alpha**

### **Overview**
The Jailbreak Mod enhances your Toybox Alpha by making the Toybox Labs cloud slicing system optional. It integrates a Pi Zero 2 running OctoPrint, allowing you to switch seamlessly between the OEM ecosystem and third-party slicers like OrcaSlicer.

At Project: Imp, we believe in giving users the power of choice. Whether you prefer the simplicity of running pre-sliced, straightforward prints or want the ability to become a true enthusiast by controlling every aspect of your print file, this mod opens the door to endless possibilities. With the Jailbreak Mod, you can unlock advanced features while preserving the printer's original functionality, enabling the best of both worlds.

---

### **What You’ll Need**
- **Hardware Requirements**:
  - **Pi Zero 2** (recommended for compact integration).  
  - **Right-angle USB B to Micro USB or USB C Adapter**.  
  - **Micro USB Male-to-Male Adapter** or **USB C to Micro USB Adapter**.  
  - **Optional Buck Converter** (if not tapping directly into the board for power).  
  - Soldering tools (optional, for splicing power connections).  
  - Mounting brackets for reconfiguring internal board positions (printable files available in the repository).  

- **Software Requirements**:
  - **OctoPrint** (installed on the Pi Zero 2).  
  - **OrcaSlicer** or another third-party slicer for creating G-code.  

---

### **Key Notes**
1. **Power Supply:**
   - USB power is **not an option**. You will need to:  
     - **Tap the UART connection** for 5V and Ground.  
     - Alternatively, use a **buck converter** to supply 5V directly from the printer’s power input.  

2. **Data Connection:**
   - The UART connection cannot be used for full communication.  
   - Use a **USB B to Micro USB/USB C Adapter** to connect the printer board to the Pi Zero 2.  

3. **Board Reconfiguration:**
   - Adapter brackets are required to reposition the internal boards and fit the Pi Zero 2 inside the Toybox Alpha case.  

---

### **Installation Steps**

#### 1. **Prepare the Hardware**
- Connect the printer’s USB B port to the Pi Zero 2 using the right-angle USB adapter.  
- Splice into the UART pins on the board to tap into 5V and Ground.  

#### 2. **Install OctoPrint on the Pi Zero 2**
- Flash OctoPrint onto a microSD card and configure it for use with the Toybox Alpha.  
- Ensure the printer is recognized when connected via USB.  

#### 3. **Mount the Pi Zero 2**
- Install the Pi Zero 2 inside the printer case using printed adapter brackets.  
- Reposition internal boards for a snug fit.  

#### 4. **Set Up OrcaSlicer**
- Configure OrcaSlicer to generate G-code for the Toybox Alpha.  
- Test slicing and sending prints through OctoPrint.  

---

### **Capabilities After Jailbreaking**
- Use OrcaSlicer or other advanced slicers with full control over print settings.  
- Access EEPROM for tweaking printer parameters (e.g., M500 commands).  
- Enable remote monitoring and print management through OctoPrint.  
- Retain the option to use Toybox Labs’ cloud slicing software.
