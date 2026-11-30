# ProtoDock

> ProtoDock is an all-in-one electronics prototyping workstation built around a custom PCB and a 3D printed enclosure. It combines a real solderless breadboard with an adjustable power supply, a built-in multimeter, and an overhead LED lamp with a magnifying glass.

## Why I am building this

Whenever I prototype circuits on a breadboard, my desk gets cluttered with a separate power supply, a bulky multimeter with loose probes, and bad lighting. I wanted to build a single compact station where I can power my breadboard rails and measure voltage, current, and resistance directly using standard Dupont jumper wires.

---

## Hardware Specifications

### 1. Base PCB and Breadboard
* **Main Board:** Custom designed PCB serving as the control deck and mounting base.
* **Prototyping Area:** Dedicated flat mounting space on the lower half of the PCB to attach a standard full-size solderless breadboard (`165 mm x 55 mm`).

### 2. Adjustable Power Supply (0 to 15V)
* **Input:** USB-C PD trigger (`20V`) or DC barrel jack.
* **Control:** Two rotary potentiometers to adjust the output voltage (`0 to 15V`) and set the current limit.
* **Output:** Physical power toggle switch and `2.54 mm` female Dupont headers so jumper wires can connect straight to the breadboard power rails.

### 3. Integrated Multimeter (V, A, Ohm)
* **Display:** I2C OLED screen showing live power supply output alongside multimeter measurements.
* **Connections:** Female Dupont pin headers on the PCB for probing circuits directly with jumper wires.
* **Measurements:**
  * **Voltage (V):** Precision voltage divider circuit with Zener diode overvoltage protection.
  * **Current (A):** High-side current shunt sensor (`INA219`) for accurate current readings.
  * **Resistance (Ohm):** Reference resistor circuit with input protection diode.

### 4. Overhead Lamp and Magnifying Glass
* **Enclosure:** 3D printed case holding the PCB securely at a comfortable desk angle.
* **Optics and Lighting:** Adjustable 3D printed arm mounted to the back of the enclosure holding a magnifying glass and an LED ring light directly above the breadboard.