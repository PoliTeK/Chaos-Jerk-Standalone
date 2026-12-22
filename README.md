# Chaos-Jerk (Spinta) — Analog Chaotic CV Generator

[![PoliTeK Student Team](https://img.shields.io/badge/PoliTeK-Politecnico%20di%20Torino-purple)](https://politek.polito.it)
[![Format](https://img.shields.io/badge/Eurorack-3U%20%7C%209HP-black)]()
[![Build](https://img.shields.io/badge/Technology-Through--Hole%20(THT)-blue)]()

**Chaos-Jerk** (also known as **Spinta**) is a fully analog chaotic CV generator module for the Eurorack format, developed by the **PoliTeK Student Team** at **Politecnico di Torino**[cite: 1, 2].

Based on J.C. Sprott's IEEE paper on simple chaotic Jerk circuits, this module produces three low-frequency chaotic Control Voltage (CV) outputs with controllable shape and amplitude[cite: 2].

---

## Features & Controls

* **Fully Analog Core:** Purely discrete/op-amp analog implementation of a chaotic "Jerk" system using a BJT-based nonlinearity[cite: 2, 4].
* **Three Chaotic Outputs:** Independent low-frequency CV outputs (`Vx_off`, `Vy_off`, `Vz_off`) conditioned and buffered for modular systems[cite: 2, 17].
* **Real-Time Parameters:**
  * **SHAPE:** Controls the chaotic behavior / trajectory shape[cite: 2].
  * **INTENSITY:** Controls the oscillation intensity / amplitude[cite: 2].
* **Power LED Indicator:** Visual confirmation of proper Eurorack power supply connection[cite: 2].
* **Beginner-Friendly DIY Build:** 100% through-hole (THT) components, low-cost off-the-shelf parts, and reverse polarity protection[cite: 4].

---

## Technical Specifications

| Specification | Value |
| :--- | :--- |
| **Format** | Eurorack (3U)[cite: 5] |
| **Width** | 9 HP (~45 mm)[cite: 5] |
| **Height** | ~128.5 mm[cite: 5] |
| **Core ICs** | TL074 quad op-amps (DIP-14 sockets recommended)[cite: 4, 10] |
| **Nonlinearity** | BC547 NPN transistor (configured as a diode)[cite: 4] |
| **Voltage Reference** | TL431 shunt regulator (output offset conditioning)[cite: 4, 17] |
| **Protection** | 1N5819 Schottky diodes (reverse polarity protection)[cite: 4] |
| **Passives** | 1/4 W E12 metal-film resistors, high-stability plastic-film capacitors[cite: 4] |
| **Front Panel** | Custom PCB material (purple solder mask with white silkscreen)[cite: 5] |

---

## Circuit Architecture

The schematic and PCB are organized into three main functional blocks:

1. **Jerk Core (`R1–R6`, `C1–C3`, `Q1`, `U1`):** Implements the three cascaded analog integrators and the nonlinear feedback loop. The base oscillation frequency is approximately given by:
   $$f \approx \frac{0.8}{2\pi R C}$$
   *(Default LTspice parameters: `C = 220nF`, `R = 82kΩ`, `RA = RB = RC = 147kΩ`)*[cite: 6, 7, 17]
2. **Output Stage (`R9–R26`, `U2–U4`):** Buffers, scales, and offsets the three chaotic state variables (`Vx`, `Vy`, `Vz`) using the TL431 reference (`Voff`) to provide stable Eurorack-ready CV outputs[cite: 6, 17].
3. **Power Supply Stage (`R27–R30`, `D1–D2`, `C4–C7`, `U5`):** Handles Eurorack power filtering and reverse-polarity protection[cite: 6, 7].

---

## Repository Contents

> *Adjust these paths to match your actual repository structure.*

* `/Gerber` — Production `.gbr` files for both the main PCB and the 9HP front panel (ready for JLCPCB, PCBWay, Eurocircuits, etc.)[cite: 4, 5].
* `/BOM` — Complete Bill of Materials with component identifiers and recommended values[cite: 4].
* `/LTspice` — Simulation files for analyzing the chaotic core and testing custom capacitor/resistor values before modifying the circuit[cite: 7, 17].
* `/Docs` — Instruction Manual (`Chaos_Jerk_Instruction_Manual_GB.pdf`) and full Technical Documentation with mathematical analysis and derivations[cite: 1, 17].

---

## Build Instructions Summary

For step-by-step photos and detailed tips, please refer to the **Instruction Manual** included in this repository[cite: 1, 17].

### Required Hardware & Tools
* Complete electronic components kit (see BOM)[cite: 4]
* Main PCB and Front Panel[cite: 4]
* 2× M3 10 mm screws and M3 nuts[cite: 4, 14]
* 2× M3 15 mm spacers[cite: 4, 14]
* Soldering station, generic tools, and Eurorack power supply[cite: 4]

### Recommended Assembly Order
1. **Resistors:** Start from the lowest-profile components stage by stage (`R1–R6` Jerk core, `R9–R26` Output stage, `R27–R30` Supply stage)[cite: 6].
2. **Capacitors:** Solder the non-polarized film capacitors (`C1–C3`, `C5`, `C7`), followed by the polarized electrolytic capacitors (`C4`, `C6` — align the **longer pin** with the **square pad**)[cite: 7].
3. **Silicon Components:** Solder the TL431 (`U5`) and BC547 (`Q1`) aligning the flat/rounded sides with the PCB silkscreen[cite: 8].
4. **Diodes & ICs:** Solder the 1N5819 Schottky diodes (`D1`, `D2` — align the white cathode band with the square pad) and the DIP-14 sockets for the TL074 op-amps[cite: 10].
5. **Mechanical Components:** Solder the potentiometers (`VR1`, `VR2`) starting with their two large chassis/ground mounting pins, then carefully align and solder the three 3.5 mm jack connectors (`J1–J3`)[cite: 11].
6. **Power LED & Front Panel:** **Do not solder `DS1` until the panel is fitted.** Insert the LED (mind polarity: shorter pin = cathode), mount the front panel using the M3 hardware and jack nuts, seat the LED cleanly through its hole, and then solder it in place[cite: 13, 14].
7. **Finish:** Press the potentiometer knobs onto the shafts and insert the TL074 ICs into their sockets (checking dot/notch orientation)[cite: 10, 16].

---

## Community & Contact

Developed with passion by the **PoliTeK Student Team** — *Politecnico di Torino*[cite: 1].

* **Website:** [politek.polito.it](https://politek.polito.it)[cite: 1]
* **Email:** [info.politek23@gmail.com](mailto:info.politek23@gmail.com)[cite: 1]
* **Telegram:** *Join our Telegram Community (add link here)*[cite: 17]

Have questions, found a bug, or want to suggest modifications? Feel free to open an issue or reach out![cite: 17]
