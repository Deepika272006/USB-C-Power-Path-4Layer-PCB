# USB Type-C Power-Path Protection with Audio Accessory Support

![PCB](https://img.shields.io/badge/PCB-4%20Layers-blue)
![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0)
![Test Points](https://img.shields.io/badge/Test%20Points-21-green)
![Status](https://img.shields.io/badge/Status-Design%20Prototype-orange)

Academic PCB Design Project | SASTRA Deemed to be University | May 2026

## Project Overview

A four-layer PCB design integrating USB Type-C connection
detection, power-path protection, auxiliary voltage regulation,
ESD protection and analog audio accessory support.

The project demonstrates schematic capture, footprint selection,
component placement, multilayer routing, manufacturing output
generation and design-for-testability considerations.

![Complete PCB routing](Images/PCB-Complete-Routing.png)

## System Architecture

The following diagram represents the conceptual functional blocks,
rather than verified pin-level connections.

```mermaid
flowchart TD
    A["USB Type-C Interface"]
    B["TUSB320 CC Controller"]
    C["TPS259230 eFuse"]
    D["CSD17571Q2 MOSFET"]
    E["TLV73333 LDO"]
    F["SN74LVC1G04 Logic"]
    G["TS5USBA224 USB / Audio Switch"]
    H["TS3A226AE Audio Detection"]
    I["Audio Jack"]
    J["TPD6E05U06 ESD Protection"]

    A --- B
    A --- C
    C --- D
    C --- E
    B --- F
    F --- G
    A --- J
    J --- G
    G --- H
    H --- I
```

## Major Components

| Component | Function |
|---|---|
| TPS259230 | eFuse power-path protection |
| TUSB320 | USB Type-C configuration detection |
| CSD17571Q2 | Power-path MOSFET |
| TLV73333 | 3.3 V voltage regulation |
| TS5USBA224 | USB and audio switching |
| TS3A226AE | Audio accessory detection |
| SN74LVC1G04 | Logic inversion |
| TPD6E05U06 | ESD protection |
| SJ-43515TS-SMT | Audio jack |

## Schematic Design

![Schematic](Images/Schematic-Capture.png)

[View scalable schematic](Images/Schematic.svg)

## PCB Design Specifications

| Parameter | Verified value |
|---|---:|
| Copper layers | 4 |
| Footprints | 69 |
| Routing segments | 642 |
| Vias | 85 |
| Copper zones | 2 |
| Test points | 21 |
| Observed track widths | 0.1, 0.2, 0.4 mm |

## Four-Layer PCB Routing

| Top Copper | Inner Copper 1 |
|---|---|
| ![Top](Images/PCB-Front.svg) | ![Inner 1](Images/PCB-Inner1.svg) |

| Inner Copper 2 | Bottom Copper |
|---|---|
| ![Inner 2](Images/PCB-Inner2.svg) | ![Bottom](Images/PCB-Back.svg) |

### Routing Distribution

| Copper layer | Segments |
|---|---:|
| Top | 426 |
| Inner 1 | 65 |
| Inner 2 | 86 |
| Bottom | 65 |
| Total | 642 |

[Detailed PCB stack-up](Documentation/PCB-Stackup.md)

## 3D PCB Visualization

| Top View | Bottom View |
|---|---|
| ![Top](Images/3D-Top-View.png) | ![Bottom](Images/3D-Bottom-View.png) |

### Perspective View

![Perspective](Images/3D-Perspective-View.png)

These are software-generated PCB visualizations,
not photographs of manufactured hardware.

## Manufacturing Outputs

| Top Gerber | Bottom Gerber |
|---|---|
| ![Top](Images/Gerber-Top-View.png) | ![Bottom](Images/Gerber-Bottom-View.png) |

### Combined Layer Visualization

![Gerber layers](Images/Gerber-Combined-Layers.png)

[Manufacturing files](Gerber/)

## Design for Testability

The PCB includes 21 dedicated test points covering
supply rails, ground references, control signals,
connector signals and USB VBUS.

[Complete test-point mapping](Documentation/Test-Points.md)

## Design Verification

The project includes native PCB design files,
schematic exports, manufacturing outputs and
dedicated test-point documentation.

| Design Deliverable | Status |
|---|---|
| Native schematic | Available |
| Four-layer PCB layout | Available |
| Schematic visualization | Available |
| Netlist | Available |
| Bill of materials | Available |
| Gerber and drill outputs | Available |
| 3D PCB visualization | Available |
| Test-point mapping | Available |

The project represents an academic PCB design prototype.
Fabrication qualification and electrical validation
remain outside the demonstrated project scope.

## Engineering Contributions

- USB Type-C interface schematic development
- Component and footprint selection
- Four-layer PCB layout and routing
- Power-path and protection circuit integration
- Audio accessory switching circuitry
- Manufacturing file preparation
- Test-point integration
- Design verification and documentation

## Technical Documentation

| Document | Description |
|---|---|
| [Circuit Working](Documentation/Circuit-Working.md) | Functional circuit blocks |
| [Design Specifications](Documentation/Design-Specifications.md) | Verified PCB statistics |
| [PCB Stack-up](Documentation/PCB-Stackup.md) | Copper layer architecture |
| [Test Points](Documentation/Test-Points.md) | TP1-TP21 mapping |
| [DFM, DFA and DFT](Documentation/DFM-DFA-DFT.md) | Engineering review |
| [Validation and Limitations](Documentation/Validation-and-Limitations.md) | Current verification status |
| [Project Files](Documentation/Project-Files.md) | Repository file guide |

## Repository Structure

```text
USB-C-Power-Path-4Layer-PCB/
├── Design/
├── Gerber/
├── BOM/
├── Images/
├── Documentation/
└── README.md
```

## Project Resources

- [Native KiCad design](Design/)
- [Manufacturing outputs](Gerber/)
- [Bill of materials](BOM/vbus.csv)
- [Complete image gallery](Images/)
- [Technical documentation](Documentation/)

## Tools

- KiCad PCB design and schematic tools
- KiCad 3D Viewer
- KiCad CLI 9.0.7
- Gerber visualization tools
- Git and GitHub

## Project Limitations

This project is an academic design prototype.
Electrical validation, USB compliance, thermal qualification
and manufacturing readiness are not established.

The academic documentation references Allegro, while
the archived native files are in KiCad format.
Design provenance requires further clarification.

## Author

**Deepika Suravarapu**

B.Tech Electronics and Communication Engineering

SASTRA Deemed to be University

Hardware Development | PCB Design | Embedded Systems

[GitHub Profile](https://github.com/Deepika272006)
