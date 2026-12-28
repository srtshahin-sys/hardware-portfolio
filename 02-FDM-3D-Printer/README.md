# Custom FDM 3D Printer — Mechanical, Electronics & Calibration Build

## Engineering Overview
A ground-up mechatronic build demonstrating full-stack hardware integration. This project combines an aluminum extrusion frame, motorized gantry kinematics, a heated toolhead assembly, custom motion controller electronics, and iterative print calibration to achieve functional prototyping capabilities.

## Build Stages & Documentation

### 1. Frame & Mechanical Assembly
Foundation build focusing on rigid kinematics and thermal isolation.

| Raw Materials & Extrusions | Upright Frame Assembly | Gantry & Heated Build Plate |
| :---: | :---: | :---: |
| ![Extrusions](./images/01-Aluminum-Extrusions-and-Hardware.webp) | ![Upright Frame](./images/02-Upright-Frame-Assembly.webp) | ![Gantry and Bed](./images/01-FDM-Printer-Gantry-and-Build-Plate.webp) |

### 2. Toolhead & Thermal Assembly
Focus on thermal management, cooling duct integration, and extrusion consistency.

![Toolhead Fan and Nozzle](./images/04-Toolhead-Fan-and-Nozzle.webp)

### 3. Open-Bench Bring-Up & Motion Electronics
*Note: The wiring photo below captures the initial open-bench bring-up and signal verification stage prior to final cable management and harness dressing.*

| Open-Bench Motion Controller Wiring | LCD Controller Ready State |
| :---: | :---: |
| ![Motion Controller Wiring](./images/03-Motion-Controller-and-Driver-Wiring.webp) | ![LCD Ready State](./images/05-Printer-LCD-Ready-State.webp) |

### 4. Functional Print Trials
Iterative validation of mechanical tolerances, first-layer adhesion, and thermal stability.

![Toolhead Printing Part](./images/03-Toolhead-Printing-a-Teal-Part.webp)

## Key Engineering Takeaways
* **Gantry Alignment:** Ensuring orthogonal movement across axes to prevent binding and layer shifting.
* **Stepper Driver Bring-Up:** Tuning Vref and microstepping for smooth low-speed operation under load.
* **Thermal Stability:** PID tuning for the hotend and heated bed to maintain temperature consistency during dynamic printing.
* **First-Layer & Dimensional Calibration:** Rigorous Z-offset and E-steps calibration routines to guarantee mechanical tolerances.
