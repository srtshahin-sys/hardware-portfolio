# 3-Stop Hydraulic & Traction Hoist Controller (Altium Designer)

## Engineering Overview
End-to-end hardware design, 2-layer mixed-technology PCB layout, 3D mechanical verification, small-batch fabrication (6 boards), and prototype assembly of a compact 3-stop industrial hoist control board (`balabar w1`). Engineered in **Altium Designer** for both **hydraulic and traction hoist/lift systems**, the board integrates opto-isolated floor/limit sensing, dual relay drive outputs, local commissioning controls, and onboard fault/status diagnostics into a rugged, service-friendly footprint.

## System Architecture & Key Subsystems

* **Embedded Control & Service Interfaces:**
  * 20-pin TSSOP microcontroller core with local bulk and high-frequency decoupling
  * Dedicated onboard **PRG PORT** (in-circuit programming header) and **SRL PORT** (serial/UART diagnostics header)
* **Power Input & Protection (`POWER IN`):**
  * 24V DC industrial supply input (`T2`) with cartridge fuse protection and transient/ESD protection diodes (`D4`, `D5`)
  * TO-220 linear regulator with extruded aluminum heatsink stepping `+24V → +5V` logic rail
  * Dedicated `+24V` and `+5V` `POWER` status LEDs
* **Opto-Isolated Field Inputs (`SHASTI & INPUTS`):**
  * 8-pin screw terminal block (`J1`) supporting 7 isolated inputs referenced to `COM`:
    * `MS1`, `MS2`, `MS3` — Floor limit / magnetic switch inputs (3 stops)
    * `ST1`, `ST2`, `ST3` — Floor call pushbutton inputs (3 stops)
    * `STP` — Emergency / stop input
  * Each input channel includes capacitive noise filtering (`C1`–`C7`), an individual SMD status indicator LED, and galvanic isolation via a dedicated **PC817-series optocoupler** (7× SOP-4 channels)
* **Dual Relay Drive Outputs (`DRIVE RELAY`):**
  * Two industrial power relays (`K1` UP / `K2` DN) routed to a 4-pin power terminal (`T1`) to drive hydraulic valve/pump or traction motor direction contactors
  * Transistor low-side coil drivers (`Q8`, `Q9`) with flyback protection diodes and onboard `RL-UP` / `RL-DN` state LEDs
* **Local Commissioning & Mode Configuration:**
  * 2-position `MODE` DIP switch (`MODE CONTROL`) with pull-ups and hardware RC debouncing for configurable operating logic
  * Onboard `UP ↑` and `DN ↓` tactile pushbuttons (`KEY CONTROL`) with RC debouncing for bench testing and local manual jogging
  * 3 diagnostic LEDs (`STATUS A / B / C`) for immediate state visibility without external tools

## PCB Layout & DFM Highlights

* **Creepage & Clearance Isolation:** Milled FR-4 air-gap isolation slots are cut directly between the relay power terminal pads (`T1`) and around the `K1`/`K2` high-voltage switching traces to separate mains/contactor circuits from low-voltage MCU logic.
* **Mixed-Technology Double-Sided Density:** Through-hole power and field-service components (pluggable terminal blocks, relays, heatsinked regulator, glass fuse, DIP switch, pushbuttons) are placed on the **Top layer**, while compact SMD logic and opto-isolation components (20-pin TSSOP MCU, 7× optocouplers, ESD diodes, passives, SMD electrolytic capacitors) are consolidated on the **Bottom layer**.
* **Industrial EMI & Thermal Practice:** Wide copper tracks for relay contact paths and 24V rails, perimeter and ground-plane stitching vias, per-channel input filtering, and clear Persian/English field-technician silkscreen labeling.
* **Small-Batch Manufacturing Verification:** Fabricated as a 6-board pilot batch (4× purple and 2× white solder mask) to validate footprint tolerances, milled slot quality, silkscreen contrast, and assembly ergonomics.

## Design-to-Hardware Lifecycle Gallery

### 1. Schematic Capture (Altium Designer)
Functional block partitioning across `POWER IN`, `DRIVE RELAY`, `SHASTI & INPUTS`, `MODE CONTROL`, `KEY CONTROL`, `PRG PORT`, and `SRL PORT`.

![Altium Schematic Overview](./images/01-Altium-Schematic-Overview.webp)

### 2. 2-Layer PCB Routing & 3D Mechanical Verification
2D copper routing showing milled isolation slots and heavy-current relay tracks, verified with Top and Bottom 3D component renders before Gerber release.

| 2D PCB Layout (Top & Bottom Copper) | 3D Render — Top Side (Power & HMI) | 3D Render — Bottom Side (SMD & Isolation) |
| :---: | :---: | :---: |
| ![Altium 2D PCB Layout](./images/02-Altium-2D-PCB-Layout.webp) | ![Altium 3D Render Top](./images/03-Altium-3D-Render-Top.webp) | ![Altium 3D Render Bottom](./images/04-Altium-3D-Render-Bottom.webp) |

### 3. Small-Batch Fabrication & Assembled Prototype
Six fabricated bare PCBs returned from manufacturing (4× purple, 2× white solder mask) alongside the fully populated and soldered prototype mounted on standoffs.

| Fabricated Bare PCBs (Batch of 6) | Assembled 3-Stop Hoist Controller Prototype |
| :---: | :---: |
| ![Fabricated Bare PCBs](./images/05-Fabricated-Bare-PCBs-Batch-of-6.webp) | ![Assembled Hoist Controller](./images/06-Assembled-Hoist-Controller-Prototype.webp) |

## Design Notes & IP Boundary

* **Field Safety:** Hardware relay outputs, fuse protection, galvanic input isolation, and physical PCB air-gap slots are engineered for reliable industrial operation. Final lift installations must comply with applicable local mechanical and electrical safety standards and external hardware interlocks.
* **Proprietary Data:** Editable Altium source files (`.SchDoc`, `.PcbDoc`), Gerber fabrication packages, complete BOMs, and production firmware source code are proprietary and withheld from public distribution. High-level visual previews and hardware photographs are shared solely to demonstrate hardware engineering competency.
