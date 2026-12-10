# PCB Design Specifications

## Design environment

- Native design format: KiCad
- Verification tool: KiCad CLI 9.0.7
- PCB architecture: Four copper layers
- Project type: Academic hardware design

## Verified PCB statistics

| Parameter | Value |
|---|---:|
| Copper layers | 4 |
| PCB footprints | 69 |
| Routing segments | 642 |
| Vias | 85 |
| Copper zones | 2 |
| Test points | 21 |

## Layer-wise routing

| Layer | Routing segments |
|---|---:|
| F.Cu | 426 |
| In1.Cu | 65 |
| In2.Cu | 86 |
| B.Cu | 65 |

## Track width distribution

| Track width | Segments |
|---|---:|
| 0.1 mm | 66 |
| 0.2 mm | 476 |
| 0.4 mm | 100 |

These values were extracted from the native PCB file.
Actual routing widths are distinct from minimum design-rule settings.

Board dimensions, dielectric thickness, copper weight and controlled
impedance require separate verification.

## Design considerations

- Multilayer signal routing
- Power distribution
- Ground return paths
- Compact component footprints
- Test-point accessibility
- USB Type-C interface protection
- Audio signal switching
