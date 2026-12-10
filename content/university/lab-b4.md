---
title: Lab B4
---

Designed a two-layer Proteus adapter PCB to connect the STM32 Nucleo to the irrigation system’s ultrasonic sensor, RPM sensor, servo, DC motor, RGB LED, and timer board.

- Used 5 V buffers for the servo, RGB, and timer-board outputs, and a 3.3 V buffer for the ultrasonic ECHO input.
- Added 10 µF bulk capacitors at the power entries, 100 nF local bypass capacitors at the IC supply pins, and four test points including GND.
- Routed the decoupling and motor connections by hand, autorouted the remaining nets, and resolved the last missing connection.
- Checked the 3D assembly and adjusted the top silkscreen for connector IDs and power polarity.

**Verification.** Proteus passed all 17 pre-production checks with zero errors or warnings before the final silkscreen adjustments.

![ECE298 Lab B4](./images/schematic.jpeg)
![ECE298 Lab B4](./images/pcb-layout.jpeg)
![ECE298 Lab B4](./images/ppc.jpeg)
![ECE298 Lab B4](./images/3d-layout-front.jpeg)
![ECE298 Lab B4](./images/3d-layout-back.jpeg)
