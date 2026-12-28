# Industrial Elevator Control System (STM32 / RS-485)

## Engineering Overview
Full-cycle design and bench/panel validation of a scalable industrial elevator control architecture. The system comprises a Main Controller Board (`V1.2 S/P`) and a Companion/Car-Top Interface Board (`ARM Cortex-M`). Hardware designed in Autodesk EAGLE, validated through extensive bench testing and integration into a functional VFD control cabinet.

## System Architecture

* **MCU:** STM32F103VET6 (ARM Cortex-M3)
* **Field Bus:** RS-485 differential signaling over traveling cable
* **Isolation & Protection:**
  * Opto-isolated digital inputs
  * Relay output bank for contactor control
  * 110V safety-chain monitoring loop
* **Local HMI:**
  * Onboard LCD displaying critical operating states (e.g., `ELV IN PARK`)
  * Floor indicator logic
  * Status LEDs and local diagnostic pushbuttons
* **Panel Integration:** Hardwired integration with VFD and contactor control cabinet

## Hardware & Validation Gallery

### Main Controller Board (`V1.2 S/P`) — Bench Validation
![Main Board V1.2 Bench](./01-Hardware-Overview/main-board-v1-2-bench.webp)

### Car-Top / Companion Interface Board
![Car-Top Interface Board](./01-Hardware-Overview/car-top-interface-board.webp)

### VFD & Contactor Control Panel Integration
![VFD Contactor Panel](./02-Panel-Integration/vfd-contactor-panel.webp)

### PCB Revision & Assembly
![Controller PCB Revision](./03-Prototypes-and-Bench-Tests/controller-pcb-revision.webp)

### Hardware in Motion (Demo)
![Motion Demo](./04-Video-Demos/motion-demo.gif)

## Design Notes & IP Boundary

* **Safety Interlocks:** Critical safety-chain hardware interlocks are implemented in physical hardware logic to ensure deterministic fail-safe behavior independent of firmware state.
* **Compliance:** While designed with industrial safety principles, this documentation does not constitute a claim of formal EN 81-20 certification for deployment in regulated jurisdictions without further local validation.
* **Proprietary Data:** Full Gerber files, schematics, and compiled firmware source are proprietary and withheld from public view.
