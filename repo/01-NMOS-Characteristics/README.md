# Experiment 1 – Characteristics of NMOS Transistor

**Objective:** To analyze the V-I characteristics of an NMOS transistor.

## Theory

The behavior of an NMOS transistor was studied by examining the output graphs of I_D vs. V_GS and I_D vs. V_DS.

- **Cutoff Region:** When V_GS < V_tn, the transistor remains off, and I_D = 0. The threshold voltage V_tn is approximately 0.4 V.
- **Saturation Region:** Occurs when V_GS > V_tn and V_DS ≥ V_GS − V_tn.
  - I_D = (1/2) μ_n C_ox (W/L) (V_GS − V_TH)²
  - From the I_D vs. V_DS graph, the saturation region begins around V_DS = 0.6 V.
- **Triode (Linear) Region:** When V_GS > V_tn but V_DS < V_GS − V_tn.
  - I_D = μ_n C_ox (W/L) [(V_GS − V_TH) V_DS − V_DS²/2]

## Procedure

1. Create a schematic.
2. Configure DC Analysis with the input gate voltage V_gs as the component parameter, sweep range 0 to 1.8 V.
3. Plot the drain current I_d.
4. Define the input gate voltage V_GS as a variable parameter.
5. Configure DC analysis for various drain-source voltage V_DS by defining it as the component parameter, sweep range 0 to 1.8 V.
6. Plot the drain current I_d.
7. Perform the parametric analysis for various values of V_gs.

## Schematic
![Schematic](img-003-003.jpg)

## Transfer Characteristics
![Transfer characteristics](img-003-004.jpg)

## Output with V_gs as Parameter
![Output with vgs parameter](img-004-006.jpg)

## Inference

Thus the experiment has been performed and verified in Cadence Virtuoso.
