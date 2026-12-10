# USB Type-C Power-Path Protection with Audio Accessory Support

Academic PCB design project — SASTRA Deemed to be University, ECE344, May 2026.

## Overview
A compact downstream-facing USB Type-C port design integrating power-path protection, connection detection and analog audio accessory support.

## Design architecture
- TPS25923 eFuse: power-path fault protection.
- TUSB320: Type-C connection and orientation detection.
- CSD17571Q2 MOSFET: reverse-current blocking stage.
- Audio switching and accessory detection circuitry.
- ESD protection and regulated auxiliary supply.

## PCB implementation
| Parameter | Specification |
| --- | --- |
| Board dimensions | 20 × 20 mm |
| Copper layers | Four |
| Component placement | Single-sided |
| Design documentation | Allegro PCB Designer |
| Archived design format | KiCad (provenance to be clarified) |

## Engineering contributions
Schematic capture, footprint selection, component placement, multilayer routing, design-rule checking and Gerber preparation.

## Validation and limitations
The academic report documents DRC verification and Gerber generation. Electrical protection performance, USB compliance, thermal behavior and audio performance are not independently validated here. USB Type-C connection support does not establish USB Power Delivery protocol compliance.

## Documentation status
Original schematic, layout, BOM and manufacturing outputs are pending repository upload and review.

## Author
Deepika Suravarapu — B.Tech Electronics and Communication Engineering.
