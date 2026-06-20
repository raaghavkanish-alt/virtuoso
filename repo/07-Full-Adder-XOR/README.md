# Experiment 7 – Full Adder Using XOR (with Delay)

**Objective:** To design and implement a full adder using XOR gates.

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

1. Create a schematic NAND, XOR, AND, OR gate.
2. Obtain the transient analysis output.
3. Ensure the functionality of the circuit and save it.
4. Create the circuit using the gates and run transient analysis.

## Circuit Diagram
![Circuit diagram](img-021-028.jpg)

## XOR Gate
![XOR gate](img-022-029.jpg)

## 2-Input AND Gate
![2-input AND gate](img-022-030.jpg)

## Outputs
![Outputs](img-023-032.jpg)

## Sum Delay
![Sum delay](img-023-033.png)

## Carry Delay
![Carry delay](img-024-034.png)

## Inference

Thus the full adder has been implemented using XOR gates and the delay has been calculated.
