# Experiment 11 – Layout Simulation

**Objective:** To generate the layout of an inverter and analyze the layout for DRC (Design Rule Check) and LVS (Layout Versus Schematic) matching.

## Theory

Layout simulation verifies the physical design of a circuit before fabrication. In Cadence Virtuoso, this involves:

1. **Design Rule Check (DRC):** Ensures the layout follows fabrication rules (width, spacing).
2. **Layout Versus Schematic (LVS):** Compares the layout with the schematic to check connectivity.
3. **Parasitic Extraction (PEX):** Extracts resistances and capacitances from the layout.
4. **Post-Layout Simulation:** Simulates the extracted circuit in Spectre/HSPICE to analyze real performance.

## Layout
![Layout](img-037-051.jpg)

## Output (DRC/LVS Check)
![Output](img-038-052.jpg)

## Inference

Thus the layout of an NMOS inverter has been performed successfully with no errors obtained.

> Note: This was originally labelled "Experiment 10" in the source record (a duplicate experiment number), but is listed here as Experiment 11 for a unique sequence.
