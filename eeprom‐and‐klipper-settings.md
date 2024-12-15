
# 🧠 **EEPROM Settings for Toybox Alpha with Klipper Equivalents**

This page documents the EEPROM settings found on the Toybox Alpha V1 and provides Klipper equivalents where applicable. These parameters are crucial for configuring motion, temperature, and extrusion, ensuring optimal print quality.

The information was sourced from [Tuorum's repository](https://github.com/tuorum/Toybox-3D-Printer-Info) and enriched with additional insights.

---

## 🔧 **Motion Configuration**

| **Axis**          | **Steps/mm (EEPROM)** | **Rotation Distance (Klipper)** | **Max Feedrate (mm/s)** | **Acceleration (mm/s²)** | **Jerk (mm/s)**  |
|--------------------|-----------------------|----------------------------------|--------------------------|---------------------------|------------------|
| **X-Axis**         | `94.1177`            | `34.018 mm` (for a GT2 belt with 20T pulley) | `100.000`               | `1000.000`               | `7.000`          |
| **Y-Axis**         | `94.1177`            | `34.018 mm` (for a GT2 belt with 20T pulley) | `100.000`               | `1000.000`               | `7.000`          |
| **Z-Axis**         | `400.0000`           | `8 mm` (for a 2 mm pitch leadscrew with 4 starts) | `10.000`                | `25.000`                 | `0.300`          |
| **Extruder (E1)**  | `92.617`             | `22.678 mm` (calculated for a standard extruder gear) | `100.000`               | `1000.000`               | `20.000`         |

**Note**: Rotation distance for Klipper can be calculated as:
```math
Rotation Distance = (Pulley Circumference / Steps per Revolution) * Microstepping Factor
```

---

## 🔥 **Temperature and Retraction Settings**

| **Parameter**               | **EEPROM Value**     | **Klipper Equivalent**          | **Description**                                                     |
|-----------------------------|----------------------|----------------------------------|---------------------------------------------------------------------|
| `Retraction Length`         | `3.000 mm`          | `retract_length: 3.0`           | Distance the filament retracts during travel moves.                 |
| `Retraction Speed`          | `40.000 mm/s`       | `retract_speed: 40.0`           | Speed of filament retraction.                                       |
| `Retraction Z-Lift`         | `0.000 mm`          | `lift_speed: 0` (omit if unused) | Height the nozzle lifts during retraction.                          |
| `Retraction Undo Speed`     | `20.000 mm/s`       | `unretract_speed: 20.0`         | Speed at which filament is pushed back after retraction.            |
| `Max Extruder Temperature`  | `275°C`             | `max_extrude_temp: 275`         | Maximum allowable temperature for the extruder.                     |
| `PID Settings (Extruder)`   | `P: 24.2800, I: 3.1900, D: 46.2400` | `pid_Kp: 24.280, pid_Ki: 3.190, pid_Kd: 46.240` | PID parameters for maintaining extruder temperature.                |

---

## 🛏️ **Printer Dimensions and Limits**

| **Dimension**   | **EEPROM Min (mm)** | **EEPROM Max (mm)** | **Klipper Max Position**       | **Size (mm)**  |
|------------------|---------------------|---------------------|---------------------------------|----------------|
| **X-Axis**       | `0.000`            | `80.000`            | `max_position: 80`             | `80.000`       |
| **Y-Axis**       | `0.000`            | `80.000`            | `max_position: 80`             | `80.000`       |
| **Z-Axis**       | `0.000`            | `98.000`            | `max_position: 98`             | `98.000`       |

**Note**: In Klipper, these values are configured in the `[stepper_*]` sections with the `position_min` and `position_max` parameters.

---

## 🧩 **Additional Notes**

- **Steps/mm to Rotation Distance Conversion**: Klipper requires rotation distance instead of steps/mm. Use the formula:
  ```math
  Rotation Distance = (Thread Pitch or Pulley Circumference) / (Steps per Revolution)
  ```
  Make sure to account for microstepping (e.g., 1/16).

- **PID Calibration for Klipper**: Use the `PID_CALIBRATE` command to recalibrate PID values for your printer:
  ```gcode
  PID_CALIBRATE HEATER=extruder TARGET=210
  SAVE_CONFIG
  ```

- **Retraction Settings**: Ensure `retract_length` and `retract_speed` match your filament and extruder capabilities for optimal performance.

---

## 📚 **References**
- [Tuorum's Repository](https://github.com/tuorum/Toybox-3D-Printer-Info)
- [RepRap G-code Wiki](https://reprap.org/wiki/G-code)
- [Klipper Documentation](https://www.klipper3d.org/)

---

This page serves as a detailed guide to understanding and translating EEPROM settings into Klipper configurations for the Toybox Alpha V1. Let us know if you'd like additional help or examples! 🚀
