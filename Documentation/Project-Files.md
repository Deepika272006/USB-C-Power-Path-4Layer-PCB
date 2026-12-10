# Project File Guide

## Design

- FOUR.kicad_pro: KiCad project configuration
- FOUR.kicad_sch: Native circuit schematic
- FOUR.kicad_pcb: Native four-layer PCB layout
- FOUR.net: Exported schematic netlist

## Gerber

Manufacturing outputs include:

- Top copper
- Inner copper 1
- Inner copper 2
- Bottom copper
- Top and bottom solder mask
- Top and bottom silkscreen
- Board outline
- Gerber job file
- Drill output

Manufacturing outputs are archived design deliverables.
They require verification before fabrication.

## BOM

vbus.csv contains the archived bill of materials.

## Images

The image gallery includes original schematic,
PCB routing, individual copper layers, 3D views
and Gerber visualization screenshots.

SVG previews were exported using KiCad CLI 9.0.7.

## Documentation

Technical specifications, circuit working,
test-point mapping, manufacturing considerations
and design verification results.
