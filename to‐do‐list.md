**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Roadmap

The items below are plans, not released features. See the [build log](Completed%E2%80%90Task) for completed work.

## In Progress

- **[Alpha Link · ESP32 touchscreen](firmware%E2%80%90guides#alpha-link)**
    - Investigate the unconfirmed heater shutdown after the [partial cube test](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/Alpha%20Link/incident.md). Check the timing of the acknowledgement, heater target and drive reading.
    - Verify a clean cancellation and cooldown before assessing a complete supervised print and part quality.

- **Toybox Alpha Jailbreak Mod**
    - Finalize hardware and software integration for the Pi Zero 2.
    - Document detailed installation steps and configuration options.
    - Ensure seamless switching between OEM and third-party slicing systems.

---

## Not Started

- **Klipper on Stock Hardware**
    - Investigate compatibility with Toybox Alpha's original electronics.
    - Test and document the process for seamless integration.

- **Generic Marlin Profile**
    - Create a versatile Marlin firmware configuration.
    - Optimize for performance and usability.

- **Backlash Adjustments**
    - Explore belt tensioning and bearing replacements to minimize axis backlash.
    - Document a step-by-step guide.

- **Ball Chain Z-Axis Mod**
    - Implement a ball chain drive system for smoother Z-axis motion.
    - Adjust EEPROM or Klipper settings to accommodate the new steps-per-mm.

---

## Planned Enhancements

- **Software-Side Optimizations Post-Klipper**
    - Fine-tune Klipper and OrcaSlicer settings for optimal performance.
    - Implement custom macros for efficiency and advanced functionality.
    - Explore advanced Klipper features like pressure advance and input shaping.

- **Hotend Upgrade**
    - Add a full-metal throat for higher-temperature printing.
    - Test with advanced materials like ABS and PETG.

- **Dual Extrusion**
    - Add a secondary extruder for dual-material or multi-color prints.
    - Document setup and calibration.

- **Heated Bed Integration**
    - Design and test a compact heated bed solution for the Toybox Alpha.
    - Evaluate power requirements and thermal performance.

- **Auto Bed Leveling Sensor**
    - Integrate a bed leveling sensor for consistent first layers.
    - Adjust Klipper settings to automate the leveling process.

---

## Exploration Ideas

- **G-code Sender Development**
    - Create a standalone G-code sender for the Toybox Alpha to bypass the OEM slicing system.
    - Include features like wireless file transfer and live print monitoring.

- **Custom Firmware Modifications**
    - Develop software that allows EEPROM settings to be modified directly from a user-friendly interface.
    - Explore the feasibility of enabling pressure advance with stock hardware.

- **Reversible Mods**
    - Design modifications (e.g., hotend upgrades, cooling systems) that can be reverted to stock functionality without permanent alterations.

- **Energy Efficiency Upgrades**
    - Investigate ways to reduce power consumption for both the printer and auxiliary components like the Pi Zero.
    - Test alternative power sources, such as high-efficiency buck converters.

- **Filament Runout and Jam Detection**
    - Implement basic sensors to detect filament runout or jams and pause prints automatically.
    - Test compatibility with existing hardware and OctoPrint plugins.

- **Noise Reduction Techniques**
    - Explore methods to make the printer quieter, such as adding dampeners or insulating the enclosure.

- **Thermal Monitoring Add-Ons**
    - Integrate thermal monitoring for hotend and bed to track performance over time.
    - Display real-time temperature data in OctoPrint.

- **Material Compatibility Tests**
    - Experiment with flexible filaments (TPU) or high-strength composites (carbon fiber blends).
    - Document slicer settings and hardware modifications needed for optimal results.

- **Compact Multi-Material Unit (MMU)**
    - Design and test a compact MMU for the Toybox Alpha.
    - Explore slicing workflows and print capabilities for multi-material functionality.

---

## 3D Printer Features to Explore

- **Chamber Heating for Advanced Materials**
    - Create a compact heating system for improved ABS and nylon printing.
    - Test temperature control and its impact on print quality.

- **Testing Advanced Materials**
    - Print with materials like ABS, nylon, and carbon fiber blends.
    - Document settings and results for each material.

- **Open-Source Repository Updates**
    - Continuously refine and share open-source designs and configurations.
    - Include guides for adapting mods to other Toybox Alpha variants.

---

[Suggest a test or share results](https://github.com/ProtoModder/ToyBox-Riot/issues).