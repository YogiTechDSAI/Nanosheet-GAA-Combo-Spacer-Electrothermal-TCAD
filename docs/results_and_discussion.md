# Results and Discussion

## 1. Summary of Actual Sentaurus-Extracted Results
- **On-State Current ($I_{ON}$)**: Across all single-$k$, wrapped combo-spacer ($T_{IN} = 1\text{–}4\text{ nm}$), and effective-channel-length ($\Delta L = -3\text{ to }+3\text{ nm}$) sweeps, extracted $I_{ON}$ values remain tightly clustered around **35–36 µA**.
- **Thermal Cut-Plane ($Y = 0$)**: Single available snapshot yielded $T_{max} = \mathbf{308.47\text{ K}}$ and $\text{TotalHeat} = \mathbf{1.427 \times 10^{13}\text{ W}\cdot\text{cm}^{-3}}$.
- **CMOS Inverter Mixed-Mode ($V_{DD} = 0.7\text{ V}$, $T_{IN} = 1\text{ nm}$, $C_L = 0$)**:
  - Switching threshold ($V_{SP}$): **~0.57 V**
  - Input transition: $1.2516 \times 10^{-11}\text{ s}$
  - Output transition: $1.4279 \times 10^{-11}\text{ s}$
  - Propagation delay ($t_{PHL}$): **~1.76 ps**

## 2. Distinction Between Sentaurus Results and Reference-Guided Curves
To maintain strict scientific accuracy:
- **Actual Sentaurus-Extracted Results**: The $I_{ON}$ tables, the single $Y = 0$ thermal snapshot ($308.47\text{ K}$, $1.427 \times 10^{13}\text{ W/cm}^3$), and the single CMOS inverter operating point ($V_{SP} \approx 0.57\text{ V}$, $t_{PHL} \approx 1.76\text{ ps}$).
- **Research-Paper & Reference-Guided Curves**: The comparison plots in `08_Graphs_and_Visualizations/` and the workbook `05_Simulation_Results/Reference_guided_simulation_data.xlsx` include digitized/reference-guided traces for $I_{ON}/I_{OFF}$, $T_{max}$, $R_{th}$, and normalized $t_{PHL}$ sweeps. These are retained for qualitative trend comparison and should not be interpreted as raw Sentaurus exports.

## 3. Limitations and Future Scope
1. **Complete $I_{OFF}$ Extraction**: Extract $I_{OFF}$ at $V_{GS} = 0\text{ V}$ for every sweep point to enable direct $I_{ON}/I_{OFF}$ validation.
2. **Per-Run Thermal Fields**: Extract $T_{max}$ and $R_{th}$ across all spacer materials, $T_{IN}$ values, and $\Delta L$ variations.
3. **Full Inverter $C_L$ Sweep**: Complete the $T_{IN}$-by-$C_L$ ($0$ to $10^{-13}\text{ F}$) mixed-mode transient sweep.
4. **Bias & Calibration Alignment**: Align gate-voltage sweep limits and model calibration with the experimental reference data.
