# Experiment 10 – Parallel Adder (NAND and XOR)

**Objective:** To simulate the working of ripple carry adders.

## Theory

A parallel adder is a combinational circuit that adds two binary numbers simultaneously using multiple full adders. It is used for adding multi-bit binary numbers efficiently.

**Structure:**

For an N-bit parallel adder, N full adders are connected in cascade.

**Inputs:**

- Two N-bit binary numbers: A = Aₙ₋₁Aₙ₋₂…A₀, B = Bₙ₋₁Bₙ₋₂…B₀
- Carry-in (C₀) (usually 0 for the first adder)

**Outputs:**

- Sum = Sₙ₋₁Sₙ₋₂…S₀ (N-bit sum)
- Carry-out (Cₙ)

**Logic Equations (for each bit i):**

- Sᵢ = Aᵢ ⊕ Bᵢ ⊕ Cᵢ
- Cᵢ₊₁ = (AᵢBᵢ) + (BᵢCᵢ) + (AᵢCᵢ)

Each full adder takes a bit from A and B, along with the carry from the previous stage, and computes the sum and carry.

## Procedure

1. Create a schematic.
2. Obtain the transient analysis output.
3. Ensure the functionality of the circuit and save it.
4. Obtain the necessary delay and power calculations.

## Circuit
![Circuit 1](img-032-044.jpg)
![Circuit 2](img-032-045.jpg)

## Outputs / Timing Diagrams
![Outputs 1](img-033-046.jpg)
![Outputs 2](img-033-047.jpg)
![Outputs 3 (photo)](img-034-048.jpg)

> Note: Photos were taken for graphs and circuit diagrams instead of screenshots previously; the delay pictures were taken at a later date.

## Delay Calculation
![Delay calculator](img-034-049.png)

## Inference

Thus the ripple carry adder has been performed and verified in Cadence Virtuoso with their timing diagrams.
