# Simulation Methodology

## 1. TCAD Platform and Workflow
The 3D electrothermal characterization was performed using **Synopsys Sentaurus TCAD** (release T-2022.03-SP2):
1. **Sentaurus Structure Editor (SDE)**: Constructed and parameterized the three-stacked nanosheet GAA geometry ($L_G = 12\text{ nm}$, $L_{SP} = 5\text{ nm}$, $W_{NS} = 20\text{ nm}$, $T_{NS} = 5\text{ nm}$, $L_{SD} = 13\text{ nm}$).
2. **Sentaurus Workbench (SWB)**: Organized sweep variables for self-heating enablement (`SHE = 0, 1`), spacer type, inner/outer spacer materials, inner-spacer thickness ($T_{IN}$), effective-channel-length variation ($\Delta L$), and CMOS inverter load capacitance ($C_L$).
3. **Sentaurus Device (SDevice)**: Executed 3D device simulations and mixed-mode CMOS inverter simulations.
4. **Sentaurus Visual (SVisual)**: Inspected TDR cut-planes ($Y = 0$) for `TotalHeat` and `LatticeTemperature` fields and extracted $I_D$–$V_G$ probe data.

## 2. Physical Models
Following the reference methodology (Liu et al., 2020), the device simulations incorporate:
- **Drift–Diffusion Transport**: Carrier transport across the nanoscale silicon channels.
- **Thermodynamic Model**: Coupled lattice-temperature calculation to capture the Self-Heating Effect (SHE).
- **Density-Gradient Quantization**: Quantum confinement correction for the $5\text{ nm}$ nanosheet thickness.
- **Mobility Degradation Models**: Accounting for doping, surface scattering, and high-field saturation.

## 3. Parameter Sweeps Performed

| Study | Configuration / Sweep | Purpose |
| :--- | :--- | :--- |
| **Single-$k$ Spacer** | $\text{SiO}_2$, $\text{Si}_3\text{N}_4$, $\text{Al}_2\text{O}_3$, $\text{HfO}_2$; $\text{SHE} = 0\text{ and }1$ | Material dependence of $I_{ON}$ and electrothermal response |
| **Wrapped Combo Spacer** | Outer $\text{HfO}_2$; inner $\text{SiO}_2$, $\text{Si}_3\text{N}_4$, $\text{Al}_2\text{O}_3$; $T_{IN} = 1\text{–}4\text{ nm}$ | Influence of inner-spacer material and thickness |
| **Underlap / Overlap** | $\Delta L = -3, -1, 0, +1, +3\text{ nm}$; inner $\text{Si}_3\text{N}_4$ / outer $\text{HfO}_2$ | Influence of effective channel length ($L_{eff} - L_G$) |
| **CMOS Inverter** | $V_{DD} = 0.7\text{ V}$; $C_L$ sweep planned from $0$ to $10^{-13}\text{ F}$ | Switching threshold ($V_{SP}$) and propagation delay ($t_{PHL}$) |

## 4. Data Extraction & Provenance
- **$I_{ON}$**: Extracted from the on-state $I_D$–$V_G$ operating point in the probe dataset.
- **$I_{OFF}$**: Requires drain current at $V_{GS} = 0\text{ V}$; complete $I_{OFF}$ probe values were not present in the supplied measured workbook.
- **$T_{max}$ and `TotalHeat`**: Read from the `LatticeTemperature` and `TotalHeat` fields in the $Y = 0$ TDR cut-plane.
- **Thermal Resistance ($R_{th}$)**: Defined in the reference paper as $R_{th} = (T_{max} - T_{amb}) / (V_{DD} \times I_{ON})$.
- **Propagation Delay ($t_{PHL}$)**: Obtained from the time difference between the input and output transitions at the switching threshold.
