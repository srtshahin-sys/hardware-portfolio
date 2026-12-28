# Custom FDM 3D Printer — Mechanical, Electronics & Klipper Firmware Build

## Engineering Overview
A ground-up mechatronic build demonstrating full-stack hardware integration. This project combines an aluminum extrusion frame with linear rails and dual-Z leadscrews, a direct-drive heated toolhead, custom-mounted power and motion electronics, **Klipper firmware with Mainsail web control**, and iterative calibration to achieve reliable multi-hour prototyping.

## Build Stages & Documentation

### 1. Frame & Linear-Rail Mechanical Assembly
Foundation build focusing on rigid kinematics, linear-rail motion, and dual-Z stability.

| Raw Materials & Extrusions | Upright Frame Assembly |
| :---: | :---: |
| ![Extrusions](./images/01-Aluminum-Extrusions-and-Hardware.webp) | ![Upright Frame](./images/02-Upright-Frame-Assembly.webp) |

| Gantry & Heated Build Plate | Dual-Z Leadscrews & Linear-Rail X-Gantry |
| :---: | :---: |
| ![Gantry and Bed](./images/01-FDM-Printer-Gantry-and-Build-Plate.webp) | ![Dual-Z Linear Rail Gantry](./images/06-Dual-Z-Linear-Rail-Gantry-Bringup.webp) |

### 2. Toolhead & Thermal Assembly
Focus on thermal management, part-cooling duct integration, and extrusion consistency.

![Toolhead Fan and Nozzle](./images/04-Toolhead-Fan-and-Nozzle.webp)

### 3. Power Supply, Electronics Enclosure & Wiring
Transition from initial open-bench signal verification to a mounted power supply and ventilated 3D-printed controller enclosure.

| Open-Bench Motion Controller Bring-Up | Mounted PSU & Ventilated Controller Enclosure |
| :---: | :---: |
| ![Motion Controller Wiring](./images/03-Motion-Controller-and-Driver-Wiring.webp) | ![PSU and Controller Enclosure](./images/07-PSU-and-Controller-Enclosure.webp) |

### 4. Firmware, HMI & Klipper/Mainsail Web Interface
Local 12864 LCD interface in a custom 3D-printed bezel alongside remote monitoring, homing, and Z-offset tuning via Klipper & Mainsail (`SHAHIN 3D-PRINTER`).

| LCD Controller Ready State | 2h 39m Print Completed (Custom LCD Bezel) | Klipper / Mainsail Web Interface |
| :---: | :---: | :---: |
| ![LCD Ready State](./images/05-Printer-LCD-Ready-State.webp) | ![LCD Print Completion](./images/08-LCD-Print-Completion-2h39m.webp) | ![Klipper Mainsail Web UI](./images/09-Klipper-Mainsail-Web-UI.webp) |

### 5. Calibration & Functional Print Trials
Iterative validation of dimensional accuracy, first-layer adhesion, overhang bridging, and tree-support behavior.

| Active Print Trial on Heated Bed | XYZ Calibration Cube (Tree Supports) | Overhang & Cylindrical Feature Test |
| :---: | :---: | :---: |
| ![Toolhead Printing Part](./images/03-Toolhead-Printing-a-Teal-Part.webp) | ![XYZ Calibration Cube](./images/10-XYZ-Calibration-Cube-Print.webp) | ![Overhang Test Print](./images/11-Overhang-and-Support-Test-Print.webp) |

## Key Engineering Takeaways
* **Gantry & Dual-Z Alignment:** Pairing linear rails with dual-Z leadscrews to eliminate binding and maintain orthogonal layer stacking.
* **Stepper Driver & Enclosure Integration:** Moving from open-bench Vref/microstepping bring-up to a ventilated controller enclosure and frame-mounted PSU.
* **Klipper & Mainsail Integration:** Configuring network-based motion control, real-time temperature telemetry, console diagnostics, and fine Z-offset tuning.
* **Dimensional & Thermal Calibration:** PID tuning for hotend/bed stability, E-steps calibration, and XYZ test-cube validation across multi-hour prints.
