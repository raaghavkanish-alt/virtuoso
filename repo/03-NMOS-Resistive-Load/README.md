# Experiment 3 – NMOS with Resistive Load

**Objective:** To design and analyze an NMOS inverter with various resistive load conditions.

## Theory

An NMOS inverter with a resistive load is one of the simplest logic inverter circuits. It consists of:

1. An NMOS transistor (M1) – acts as a switch.
2. A resistive load (R) – connected between V_DD and the drain of M1.

**Operation:**

- **Input Low (V_in = 0 V):** NMOS is OFF, no conduction. No current flows through R, so V_out ≈ V_DD (logic HIGH).
- **Input High (V_in = V_DD):** NMOS is ON (saturation or linear region). Current flows through R causing a voltage drop, so V_out ≈ V_DS,sat (logic LOW).

**Disadvantages:**

- High power dissipation when the transistor is ON (static power consumption).
- Slow operation due to large RC time constants.
- Not ideal for modern CMOS circuits, but useful for basic analysis and understanding MOS logic.

## Procedure

1. Create a schematic.
2. Configure DC Analysis with the input gate voltage V_gs as the component parameter, sweep range 0 to 1.8 V.
3. Plot the drain current I_D.
4. Define the resistance R as a variable parameter "x".
5. Configure DC analysis for various drain-source voltage V_ds by defining it as the component parameter, sweep range 0 to 1.8 V.
6. Plot the drain current I_D.
7. Perform the parametric analysis for various values of R.
8. In the schematic, define an input pattern using V_bit and perform the transient analysis.

## Circuit
![Circuit](img-009-011.jpg)

## Outputs (Transient)
![Transient outputs](img-010-012.jpg)

## V_o vs V_i Transfer Characteristics for Different Channel Lengths
![Transfer characteristics](img-010-013.jpg)

## Characteristics for Resistive Load
![Resistive load characteristics](img-011-014.jpg)

## Inference

Thus the effects of resistive load on an NMOS transistor have been verified and simulated using Cadence Virtuoso. The NMOS with resistive load gives a strong one but a weak zero.
