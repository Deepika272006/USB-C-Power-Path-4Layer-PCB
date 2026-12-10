# Design for Testability

The PCB incorporates 21 dedicated test points
for monitoring power rails, control signals,
connector signals and ground references.

| Test Point | PCB Net | Function |
|---|---|---|
| TP1 | Net-(U2-ID) | Controller ID signal |
| TP2 | PWR_EN | Power enable |
| TP3 | Net-(U2-VBUS_DET) | VBUS detection |
| TP4 | VDD | Supply voltage |
| TP5 | Net-(U2-INT_N_OUT3) | Controller status |
| TP6 | AUDI0_EN | Audio enable |
| TP7 | ADDR | Address configuration |
| TP8 | PORT | Port configuration |
| TP9 | Net-(J4-Pin_3) | Connector signal |
| TP10 | Net-(J5-Pin_3) | Connector signal |
| TP11 | +5V | 5 V supply |
| TP12 | Net-(J6-Pin_1) | Connector signal |
| TP13 | USB_C_VBUS | USB bus voltage |
| TP14 | Net-(U6-BFET) | MOSFET control |
| TP15 | GND | Ground reference |
| TP16 | GND | Ground reference |
| TP17 | GND | Ground reference |
| TP18 | GND | Ground reference |
| TP19 | GND | Ground reference |
| TP20 | GND | Ground reference |
| TP21 | GND | Ground reference |

## Testability Features

- Dedicated power monitoring points
- Accessible control signals
- Seven ground reference points
- USB VBUS monitoring
- Support for systematic hardware debugging
- Provision for multimeter and oscilloscope measurements

The test points provide access for future
electrical and functional validation.
