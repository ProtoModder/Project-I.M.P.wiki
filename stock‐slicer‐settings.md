**[Toybox Riot Mod](Home)**  /  Alpha V1  /  [ProtoModder](https://github.com/ProtoModder/Project-I.M.P)

# Stock slicer settings

This page documents the stock slicing parameters for the Toybox Alpha V1, as extracted from G-code logs. These settings are part of the default configuration used in the Toybox Labs ecosystem, retrieved via the repository by [Tuorum](https://github.com/tuorum/Toybox-3D-Printer-Info).

## General Print Settings

| Parameter                  | Value                |
|----------------------------|----------------------|
| **Layer Height**           | 0.3 mm              |
| **First Layer Height**     | 100% (0.3 mm)       |
| **Nozzle Diameter**        | 0.4 mm              |
| **Extrusion Multiplier**   | 1                   |
| **Filament Diameter**      | 1.75 mm             |
| **Material**               | PLA (inferred)      |

---

## Speeds and Retraction

| Parameter                      | Value                |
|--------------------------------|----------------------|
| **Print Speed**                | 60 mm/s             |
| **Max Print Speed**            | 80 mm/s             |
| **Travel Speed**               | 60 mm/s             |
| **Solid Infill Speed**         | 25 mm/s             |
| **Top Solid Infill Speed**     | 40 mm/s             |
| **Infill Speed**               | 60 mm/s             |
| **Perimeter Speed**            | 40 mm/s             |
| **External Perimeter Speed**   | 60% (24 mm/s)       |
| **Small Perimeter Speed**      | 80% (48 mm/s)       |
| **Bridge Speed**               | 40 mm/s             |
| **Gap Fill Speed**             | 40 mm/s             |
| **Retraction Distance**        | 2 mm                |
| **Retraction Speed**           | 40 mm/s             |

---

## Temperature and Cooling

| Parameter                      | Value                |
|--------------------------------|----------------------|
| **Nozzle Temperature**         | 210°C               |
| **Bed Temperature**            | 0°C (no heated bed) |
| **Cooling Enabled**            | Yes                 |
| **Fan Always On**              | Yes                 |
| **Fan Speed**                  | 100%                |
| **Disable Fan for First Layers**| No                 |
| **Fan Below Layer Time**       | 60 seconds          |

---

## Infill and Support

| Parameter                      | Value                |
|--------------------------------|----------------------|
| **Infill Density**             | 17%                 |
| **Infill Pattern**             | Honeycomb           |
| **Infill Overlap**             | 75%                 |
| **Top/Bottom Pattern**         | Rectilinear         |
| **Support Enabled**            | No                  |
| **Support Pattern**            | Rectilinear         |
| **Support Interface Layers**   | 3                   |
| **Support Spacing**            | 2.5 mm              |
| **Support Contact Distance**   | 0.4 mm              |

---

## Perimeters and Skirts

| Parameter                      | Value                |
|--------------------------------|----------------------|
| **Perimeters**                 | 3                   |
| **Skirts**                     | 2                   |
| **Skirt Distance**             | 4 mm                |
| **Top/Bottom Solid Layers**    | 3                   |
| **Seam Position**              | Aligned             |
| **First Layer Speed**          | 75% (45 mm/s)       |

---

## Additional Notes

- These settings are designed for simplicity and compatibility with the Toybox Labs ecosystem.
- **Important**: Modifications to the printer firmware or hardware will remove compatibility with these settings.
- The data was extracted from the repository by [Tuorum](https://github.com/tuorum/Toybox-3D-Printer-Info).

---

## Attribution

The information on this page was retrieved and analyzed from the [Toybox-3D-Printer-Info repository](https://github.com/tuorum/Toybox-3D-Printer-Info), maintained by [Tuorum](https://github.com/tuorum). Special thanks for their valuable contributions to the Toybox 3D printer community!
