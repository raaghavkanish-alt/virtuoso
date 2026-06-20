# Experiment 4 – Design and Analysis of CMOS Inverter

**Objective:** To design a CMOS inverter and analyze its characteristics.

## Theory

The CMOS (Complementary Metal-Oxide-Semiconductor) Inverter is the fundamental building block of CMOS digital circuits. It consists of:

1. PMOS transistor (T1) – connected between V_DD and the output.
2. NMOS transistor (T2) – connected between the output and ground (V_SS).

**Operation:**

- **Input Low (V_in = 0 V):** PMOS is ON, NMOS is OFF. Output connects to V_DD → V_out = V_DD (logic HIGH).
- **Input High (V_in = V_DD):** PMOS is OFF, NMOS is ON. Output connects to V_SS (0 V) → V_out = 0 V (logic LOW).

## Procedure

1. Create a schematic and define the input pattern as necessary.
2. Perform transient analysis and obtain the transient signals.
3. Perform DC analysis having the input as V_pulse / V_dc, varying it from 0 to 1.8 V, and plot the output voltage.

## Circuit Diagram
![Circuit diagram](img-013-015.jpg)

## Waveform
![Waveform](img-013-016.jpg)

## Power
![Power](img-014-018.jpg)

## DC Transfer Characteristics & Power
![DC and power](img-014-019.jpg)

## Inference

Thus the CMOS inverter has been designed and verified in Virtuoso and its power graph has been plotted.
