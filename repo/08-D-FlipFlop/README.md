# Experiment 8 – D Flip-Flop

**Objective:** To design, simulate, and verify the working of a D flip-flop.

## Theory

A D Flip-Flop stores a single bit of data and is widely used in sequential circuits. It ensures that the output changes only on the clock edge.

**Structure:**

- **Inputs:**
  - D (data input) – value to be stored.
  - CLK (clock input) – controls when data is latched.
- **Outputs:**
  - Q (stored output).
  - Q̅ (complement of Q).

**Operation:**

- On the rising (or falling) edge of the clock: Q = D (the value of D is stored and appears at Q).
- The output remains constant until the next clock edge.

## Procedure

1. Create a schematic.
2. Obtain the transient analysis output.
3. Ensure the functionality of the circuit and save it.
4. Obtain the necessary delay and power calculations.

## Circuit Diagram
![Circuit diagram](img-025-035.jpg)

## Schematic (2-input NAND building block) and Outputs
![Schematic and outputs](img-026-036.jpg)
![Outputs](img-026-037.jpg)

## Power
![Power](img-027-038.jpg)

## Inference

Thus the power graph and truth table of the flip-flop have been designed and verified using Cadence Virtuoso.
