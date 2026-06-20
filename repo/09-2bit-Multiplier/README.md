# Experiment 9 – 2-Bit Multiplier

**Objective:** To perform and verify the functioning of a 2-bit multiplier.

## Theory

A 2-bit multiplier multiplies two 2-bit binary numbers to produce a 4-bit product.

**Inputs:**

- A = A₁A₀ (multiplicand)
- B = B₁B₀ (multiplier)

**Outputs:**

- P = P₃P₂P₁P₀ (4-bit product)

**Logic Equations:**

- P₀ = A₀B₀ (least significant bit)
- P₁ = (A₁B₀) ⊕ (A₀B₁)
- P₂ = (A₁B₁) ⊕ (A₀B₁A₁B₀)
- P₃ = A₁B₁ (most significant bit)

**Implementation:**

- Uses AND gates for bitwise multiplication.
- Uses XOR gates and adders for sum generation.

## Procedure

1. Create a schematic.
2. Obtain the transient analysis output.
3. Ensure the functionality of the circuit and save it.
4. Obtain the necessary delay and power calculations.

## Circuits

### Full Schematic
![Full schematic](img-029-039.jpg)

### 2-Input AND Gate
![2-input AND gate](img-029-040.jpg)

### Half Adder
![Half adder](img-029-041.jpg)

## Outputs
![Outputs](img-030-042.jpg)

## Delay / Power Calculation
![Delay and power](img-030-043.jpg)

## Inference

Thus the 2-bit multiplier has been performed and verified with delay in Cadence Virtuoso.
