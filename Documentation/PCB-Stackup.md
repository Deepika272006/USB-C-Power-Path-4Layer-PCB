# Four-Layer PCB Architecture

The PCB incorporates four copper layers for signal
routing and power distribution.

## Layer Structure

```mermaid
flowchart TD
    A["L1 - Top Copper"]
    B["Dielectric"]
    C["L2 - Inner Copper 1"]
    D["Dielectric Core"]
    E["L3 - Inner Copper 2"]
    F["Dielectric"]
    G["L4 - Bottom Copper"]

    A --- B --- C --- D --- E --- F --- G
```

## Routing Distribution

| Layer | Routing Segments |
|---|---:|
| F.Cu | 426 |
| In1.Cu | 65 |
| In2.Cu | 86 |
| B.Cu | 65 |
| Total | 642 |

## Top Copper

![Top](../Images/PCB-Top-Copper.png)

## Inner Copper 1

![Inner 1](../Images/PCB-Inner1.svg)

## Inner Copper 2

![Inner 2](../Images/PCB-Inner2.svg)

## Bottom Copper

![Bottom](../Images/PCB-Bottom-Copper.png)

## Design Features

- Four-layer routing architecture
- 85 vias for interlayer connectivity
- 642 routing segments
- Two copper zones
- Track widths of 0.1 mm, 0.2 mm and 0.4 mm

The stack-up diagram represents copper layer order.
Physical dielectric thickness and copper weights
depend on the selected fabrication stack-up.
