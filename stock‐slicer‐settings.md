**[ToyBox-Riot](Home)**  /  Alpha  /  [ProtoModder](https://github.com/ProtoModder/ToyBox-Riot)

# Stock slicer settings

Tuorum’s [G-code notes](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/Toybox%20print%20settings%20-%20from%20g-code%20log.txt) contain two job records with different filament totals. The tables summarize the recorded settings. They describe historical jobs and do not establish factory defaults for every revision.

**Do not use the 200 × 200 mm bed shape from the comments as measured travel.** [Compare the controller configurations](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/MKS_Robin_Nano_V1%20%28Tuorum%20Repo%29/README.md) and identify the [hardware layout](Tuorum-hardware-reference) first. Temperatures below are values in the files only.

## General Print Settings

| Parameter                  | Value                |
|----------------------------|----------------------|
| **Layer Height**           | 0.3 mm              |
| **First Layer Height**     | 100% (0.3 mm)       |
| **Nozzle Diameter**        | 0.4 mm              |
| **Extrusion Multiplier**   | 1                   |
| **Filament Diameter**      | 1.75 mm             |
| **Material**               | Unconfirmed      |

---

## Speeds and Retraction

| Parameter                      | Value                |
|--------------------------------|----------------------|
| **Print speed in the author’s summary**                | 60 mm/s             |
| **Max Print Speed**            | 80 mm/s             |
| **Travel Speed**               | 60 mm/s             |
| **Solid Infill Speed**         | 25 mm/s             |
| **Top Solid Infill Speed**     | 40 mm/s             |
| **Infill Speed**               | 60 mm/s             |
| **Perimeter Speed**            | 40 mm/s             |
| **External Perimeter Speed**   | 60%       |
| **Small Perimeter Speed**      | 80%       |
| **Bridge Speed**               | 40 mm/s             |
| **Gap Fill Speed**             | 40 mm/s             |
| **Retraction Distance**        | 2 mm                |
| **Retraction Speed**           | 40 mm/s             |

---

## Temperature and Cooling

| Parameter                      | Value                |
|--------------------------------|----------------------|
| **Nozzle Temperature**         | 210°C               |
| **Bed Temperature**            | 0°C in the job |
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
| **First Layer Speed**          | 75%       |

---

## Reading the logs

The job comments express several speeds as percentages. The base speed depends on the feature being printed. The summary’s 60 mm/s figure cannot convert every percentage to a fixed speed.

The [Kiri:Moto profile](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/toybox.km) and [sample G-code](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/source/tb2.gcode) are separate artifacts. Neither has been validated as an OrcaSlicer profile or an Alpha Link test job. The [file index](https://github.com/ProtoModder/ToyBox-Riot/blob/main/Software/OEM%20Hardware%20Resource%20Repos/Tuorum/files.md) records each source independently.

## Attribution

The information on this page was retrieved and analyzed from the [Toybox-3D-Printer-Info repository](https://github.com/tuorum/Toybox-3D-Printer-Info), maintained by [Tuorum](https://github.com/tuorum). Special thanks for their valuable contributions to the Toybox 3D printer community!
