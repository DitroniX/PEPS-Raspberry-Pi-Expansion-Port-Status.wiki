# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/PEPS-Raspberry-Pi-Expansion-Port-Status/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/PEPS-Raspberry-Pi-Expansion-Port-Status/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/PEPS-Raspberry-Pi-Expansion-Port-Status/blob/cb007ead13737a142202ea6d2d198b8ad8bb7855/Datasheets%20and%20Information/Diagrams/peps-Board-Devices-and-Interfaces-1.2505.103-r2.pdf?v=902bda1bd7a68f5e" target="_blank" rel="noopener noreferrer">Printable PDF — PEPS — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/PEPS-Raspberry-Pi-Expansion-Port-Status/cb007ead13737a142202ea6d2d198b8ad8bb7855/Datasheets%20and%20Information/Diagrams/peps-Board-Devices-and-Interfaces-1.2505.103-r2.png?v=a69baddeedb7f521" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/PEPS-Raspberry-Pi-Expansion-Port-Status/cb007ead13737a142202ea6d2d198b8ad8bb7855/Datasheets%20and%20Information/Diagrams/peps-Board-Devices-and-Interfaces-1.2505.103-r2.png?v=a69baddeedb7f521" alt="PEPS board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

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
