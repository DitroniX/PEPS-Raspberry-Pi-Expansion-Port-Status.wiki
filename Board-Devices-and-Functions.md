# Board devices and functions

This is the canonical device reference for **PEPS**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **PEPS Pi SIDEHat 1.2505.103 Schematic.pdf** (1 sheet).

PEPS provides direct header-signal indication. It has no separate MCU, I2C address, or application firmware to install on the board.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| GPIO indicator LED array | Shows the state of the connected Raspberry Pi header signals. | Direct electrical indication; no separately addressed peripheral or board firmware |

## Interface and component references

See the project Wiki home for the board connection and layout illustrations.

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/PEPS-Raspberry-Pi-Expansion-Port-Status/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
