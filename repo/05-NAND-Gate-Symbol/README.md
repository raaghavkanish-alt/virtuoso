# Experiment 5 – Design of NAND Gate and Symbol Creation

**Objective:** To design a 3-input NAND gate circuit, create a symbol, and check the functionality.

## Theory

A CMOS NAND gate consists of:

1. Two (or more) NMOS transistors in series (pull-down network).
2. Two (or more) PMOS transistors in parallel (pull-up network).

**Operation:**

- **Both Inputs Low (A = 0, B = 0):** PMOS ON, NMOS OFF → Output = 1.
- **One Input High:** One PMOS ON, one NMOS OFF → Output = 1.
- **Both Inputs High (A = 1, B = 1):** PMOS OFF, NMOS ON → Output = 0.

**Advantages:**

- Low power consumption (static CMOS design).
- Fast operation due to complementary logic.

## Procedure

1. Create a schematic NAND gate.
2. Obtain the transient analysis output.
3. Ensure the functionality of the circuit and save it.
4. For symbol creation: Create cell view from cell view.
5. Assign the input and output pin positions.
6. Edit the opened symbol (default rectangle) according to the gate using polygon and circle options.
7. Save the symbol; in a new schematic, check the functionality by using the symbol as an instance.

## Circuit
![Circuit](img-016-020.jpg)

## Waveform
![Waveform](img-016-021.jpg)

## Symbol
*(taken from another experiment)*

![Symbol](img-017-023.png)

## Inference

Thus the 3-input NAND gate has been designed and verified in Cadence Virtuoso. It has also been designed and modelled into a symbol as shown above.
