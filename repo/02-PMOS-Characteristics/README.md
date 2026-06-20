# Experiment 2 – Characteristics of PMOS Transistor

**Objective:** To analyze the characteristics of a PMOS transistor.

## Theory

The behavior of a PMOS transistor was studied by analyzing the output graphs of I_D vs. V_SG and I_D vs. V_SD.

- **Cutoff Region:** When V_SG < |V_tp|, the transistor remains off, and I_D = 0. The threshold voltage V_tp is approximately −0.4 V.
- **Saturation Region:** Occurs when V_SG > |V_tp| and V_SD ≥ V_SG − |V_tp|.
  - I_D = (1/2) μ_p C_ox (W/L) (V_SG − |V_TH|)²
  - From the I_D vs. V_SD graph, the saturation region begins around V_SD = −0.6 V.
- **Triode (Linear) Region:** When V_SG > |V_tp| but V_SD < V_SG − |V_tp|.
  - I_D = μ_p C_ox (W/L) [(V_SG − |V_TH|) V_SD − V_SD²/2]

PMOS behaves similarly to NMOS but with inverted voltage polarities.

## Procedure

1. Create a schematic.
2. Configure DC Analysis with the input gate voltage V_sg as the component parameter, sweep range 0 to 1.8 V.
3. Plot the drain current I_d.
4. Define the input gate voltage V_sg as a variable parameter.
5. Configure DC analysis for various drain-source voltage V_sd by defining it as the component parameter, sweep range 0 to 1.8 V.
6. Plot the drain current I_d.
7. Perform the parametric analysis for various values of V_sg.

## Circuit Diagram
![Circuit diagram](img-007-009.jpg)

## Output: I_D vs V_SG
![Output Id vs Vsg](img-007-010.jpg)

## Inference

Thus the PMOS experiment has been performed and verified in Cadence Virtuoso.
