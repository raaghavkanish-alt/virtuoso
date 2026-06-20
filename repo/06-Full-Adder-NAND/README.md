# Experiment 6 – Full Adder Using 2-Input NAND (with Delay)

**Objective:** To create a NAND gate and use it to build a full adder to obtain sum and carry with 3 inputs A, B, and C_in.

## Theory

A Full Adder is a combinational circuit that adds three inputs:

1. A (first input)
2. B (second input)
3. C_in (carry-in from previous stage)

**Outputs:**

- Sum (S) = A ⊕ B ⊕ C_in
- Carry-out (C_out) = AB + BC_in + AC_in

**Working:**

- If an even number of inputs are 1, Sum = 0; otherwise, Sum = 1.
- Carry is generated when at least two inputs are 1.

## Procedure

1. Create a schematic NAND gate.
2. Obtain the transient analysis output.
3. Ensure the functionality of the circuit and save it.
4. Create the full-adder circuit using NAND gates and run transient analysis.

## Circuit
![Circuit](img-018-024.jpg)

## Outputs
![Outputs](img-019-025.jpg)

## Delay (Carry and Sum)
![Delay table](img-019-026.jpg)

## Inference

Thus the full adder has been implemented using 2-input NAND gates and their outputs have been plotted along with delays for sum and carry.
