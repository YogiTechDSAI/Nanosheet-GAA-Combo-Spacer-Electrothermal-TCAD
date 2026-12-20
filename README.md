# Electrothermal Characterization of a 7-nm Nanosheet Gate-All-Around Transistor with a Vertically Wrapped Combo Spacer

> **3D Synopsys Sentaurus TCAD investigation of electrothermal characteristics, spacer engineering, and CMOS inverter behaviour in three-stacked nanosheet GAA transistors.**

[![Platform](https://img.shields.io/badge/Platform-Synopsys%20Sentaurus%20TCAD-blue)](#14-tools-and-technologies)
[![Node](https://img.shields.io/badge/Technology%20Node-7--nm%20Nanosheet%20GAA-teal)](#4-three-stacked-nanosheet-gaa-device-architecture)
[![Institute](https://img.shields.io/badge/Institute-IIITDM%20Kancheepuram-indigo)](#16-references-and-contributors)

---

## 1. Project Overview
This repository presents a 3D TCAD study and implementation of a **three-stacked nanosheet Gate-All-Around (GAA) transistor** at the 7-nm technology node, focusing on **spacer engineering** to balance electrical drive performance and **self-heating effect (SHE)** mitigation. Based on the reference work by R. Liu et al. (*IEEE Transactions on Electron Devices*, June 2020), the project evaluates single-$k$ spacers, a **vertically wrapped dual-material combo spacer** (inner thermally conductive dielectric + outer high-$\kappa$ $\text{HfO}_2$), effective-channel-length ($\Delta L$) variations, and mixed-mode **CMOS inverter** characteristics.

## 2. Research Motivation
As MOSFETs scale to the 7-nm node, nanosheet GAA architectures provide superior electrostatic gate control and scalable channel width. However, surrounding the thin silicon channels with low-thermal-conductivity gate dielectrics and spacers traps Joule heat near the channel–drain extension region. This **self-heating effect (SHE)** elevates lattice temperature, degrades carrier mobility, and threatens device reliability. A single-material spacer forces a trade-off between high-$\kappa$ gate-fringe-field coupling and high-thermal-conductivity heat extraction.

## 3. Project Objectives
- Reproduce the 3D three-stacked nanosheet GAA reference geometry in **Sentaurus Structure Editor (SDE)**.
- Investigate single-$k$ spacer materials ($\text{SiO}_2$, $\text{Si}_3\text{N}_4$, $\text{Al}_2\text{O}_3$, $\text{HfO}_2$) with and without SHE.
- Evaluate a **vertically wrapped combo spacer** ($\text{HfO}_2$ outer spacer; $\text{SiO}_2$, $\text{Si}_3\text{N}_4$, $\text{Al}_2\text{O}_3$ inner spacers) across inner-spacer thickness $T_{IN} = 1\text{–}4\text{ nm}$.
- Analyze effective-channel-length variation ($\Delta L = L_{eff} - L_G \in \{-3, -1, 0, +1, +3\}\text{ nm}$).
- Inspect 3D thermal fields (`TotalHeat`, `LatticeTemperature`) and perform mixed-mode **CMOS inverter** transient and VTC analysis.

## 4. Three-Stacked Nanosheet GAA Device Architecture
The device consists of three vertically stacked silicon nanosheet channels surrounded by a TiN metal gate ($\text{EOT} = 1\text{ nm}$), flanked by $5\text{ nm}$ spacers and $13\text{ nm}$ source/drain extensions with tungsten (W) contacts connected to M0, over a $100\text{ nm}$ bulk substrate with P-type ground-plane isolation.

## 5. Reference Device Dimensions and Parameters

| Parameter | Symbol | Reference Value | Description |
| :--- | :--- | :--- | :--- |
| Gate length | $L_G$ | $12\text{ nm}$ | Physical gate length |
| Spacer length | $L_{SP}$ | $5\text{ nm}$ | Total spacer length |
| Nanosheet width | $W_{NS}$ | $20\text{ nm}$ | Width of each nanosheet |
| Nanosheet thickness | $T_{NS}$ | $5\text{ nm}$ | Silicon sheet thickness |
| Source/drain length | $L_{SD}$ | $13\text{ nm}$ | Source/drain region length |
| Effective oxide thickness | $\text{EOT}$ | $1\text{ nm}$ | Gate dielectric equivalent thickness |
| Bulk thickness | $T_{\text{Bulk}}$ | $100\text{ nm}$ | Substrate/bulk thickness used in the model |
| Channel doping | $N_{ch}$ | $1 \times 10^{15}\text{ cm}^{-3}$ | Reference channel concentration |
| Source/drain doping | $N_{SD}$ | $1 \times 10^{21}\text{ cm}^{-3}$ | Reference source/drain concentration |
| Ground-plane doping | $N_{GP}$ | $1 \times 10^{18}\text{ cm}^{-3}$ | P-type isolation region |

## 6. Single-k Spacer Investigation ($\text{SiO}_2$, $\text{Si}_3\text{N}_4$, $\text{Al}_2\text{O}_3$, $\text{HfO}_2$)
*Actual Sentaurus-extracted $I_{ON}$ probe values (approximately $35\text{–}36\text{ }\mu\text{A}$):*

| Spacer Material | Relative Permittivity ($\kappa$) | $I_{ON}$ without SHE (µA) | $I_{ON}$ with SHE (µA) |
| :--- | :---: | :---: | :---: |
| $\text{SiO}_2$ | 3.9 | 35.4083 | 36.0999 |
| $\text{Si}_3\text{N}_4$ | 7.5 | 35.8174 | 34.9472 |
| $\text{Al}_2\text{O}_3$ | 9.0 | 36.3628 | 36.0999 |
| $\text{HfO}_2$ | 22.0 | 36.2946 | 35.5574 |

![ON/OFF ratio vs spacer permittivity](08_Graphs_and_Visualizations/Fig3b_ON_OFF_ratio_reference_estimate.png)
*Figure 1: ON/OFF ratio versus spacer relative permittivity (reference-guided comparison).*

![Thermal resistance and Tmax vs thermal conductivity](08_Graphs_and_Visualizations/Fig3c_Tmax_Rth_reference_estimate.png)
*Figure 2: Thermal resistance ($R_{th}$) and maximum lattice temperature ($T_{max}$) versus spacer thermal conductivity (reference-guided comparison).*

## 7. Vertically Wrapped Combo-Spacer Architecture
To combine strong gate-fringe electrostatics with improved heat dissipation, a vertically wrapped dual-material spacer is used:
- **Outer Spacer**: High-$\kappa$ $\text{HfO}_2$ ($\kappa = 22.0$).
- **Inner Spacer**: $\text{SiO}_2$, $\text{Si}_3\text{N}_4$, or $\text{Al}_2\text{O}_3$ with thickness $T_{IN}$ swept from $1\text{ nm}$ to $4\text{ nm}$ (total $L_{SP} = 5\text{ nm}$).

## 8. Inner-Spacer Thickness Investigation ($1\text{–}4\text{ nm}$)
*Actual Sentaurus-extracted $I_{ON}$ probe values:*

| $T_{IN}$ (nm) | $\text{SiO}_2$ $I_{ON}$ (µA) | $\text{Si}_3\text{N}_4$ $I_{ON}$ (µA) | $\text{Al}_2\text{O}_3$ $I_{ON}$ (µA) |
| :---: | :---: | :---: | :---: |
| 1 | 36.0999 | 36.1677 | 35.5574 |
| 2 | 35.9643 | 35.9643 | 36.2356 |
| 3 | 35.7609 | 35.4218 | 36.0321 |
| 4 | 35.6253 | 35.2862 | 35.4218 |

![ON/OFF ratio vs inner-spacer thickness](08_Graphs_and_Visualizations/Fig7b_ON_OFF_ratio_reference_estimate.png)
*Figure 3: ON/OFF ratio versus inner-spacer thickness (shape comparison / reference-guided).*

![Maximum lattice temperature vs inner-spacer thickness](08_Graphs_and_Visualizations/Fig8a_Tmax_reference_estimate.png)
*Figure 4: Maximum lattice temperature ($T_{max}$) versus inner-spacer thickness $T_{IN}$ (reference-guided).*

![Thermal resistance vs inner-spacer thickness](08_Graphs_and_Visualizations/Fig8b_Rth_reference_estimate.png)
*Figure 5: Thermal resistance ($R_{th}$) versus inner-spacer thickness $T_{IN}$ (reference-guided).*

## 9. Effective-Channel-Length Variation ($\Delta L = -3\text{ to }+3\text{ nm}$)
Using the inner-$\text{Si}_3\text{N}_4$ / outer-$\text{HfO}_2$ combo spacer, $\Delta L = L_{eff} - L_G$ was swept across $-3, -1, 0, +1, +3\text{ nm}$:

| $\Delta L = L_{eff} - L_G$ (nm) | $I_{ON}$ (µA) |
| :---: | :---: |
| -3 | 35.7609 |
| -1 | 35.9643 |
| 0 | 36.0321 |
| +1 | 35.6253 |
| +3 | 35.4896 |

![ON/OFF ratio vs delta L](08_Graphs_and_Visualizations/Fig9a_ratio_reference_estimate.png)
*Figure 6: ON/OFF ratio versus effective-channel-length variation $\Delta L$ (reference-guided).*

![Normalized electrothermal characteristics vs delta L](08_Graphs_and_Visualizations/Fig9c_normalized_thermal_electrical_reference_estimate.png)
*Figure 7: Normalized electrothermal characteristics ($T_{max}$, $R_{th}$, $I_{ON}$) versus $\Delta L$ (reference-guided).*

## 10. Self-Heating Effect and Electrothermal Analysis
A Sentaurus Visual cut-plane at $Y = 0$ was inspected for `TotalHeat` and `LatticeTemperature`:
- **Maximum Observed Lattice Temperature ($T_{max}$)**: **308.47 K**
- **Total Heat (`TotalHeat`)**: **$1.427 \times 10^{13}\text{ W/cm}^3$**

*(Note: This is a single reported Sentaurus thermal-field snapshot, not a complete material-by-material or thickness-sweep thermal dataset.)*

## 11. CMOS Inverter Mixed-Mode Analysis
A mixed-mode CMOS inverter ($V_{DD} = 0.7\text{ V}$, PWL input transition, $T_{IN} = 1\text{ nm}$, $C_L = 0$) was simulated in Sentaurus Device:
- **Switching Threshold ($V_{SP}$)**: **~0.57 V**
- **Input Transition**: $1.2516 \times 10^{-11}\text{ s}$
- **Output Transition**: $1.4279 \times 10^{-11}\text{ s}$
- **Propagation Delay ($t_{PHL}$)**: **~1.76 ps**

![CMOS inverter VTC](08_Graphs_and_Visualizations/Fig10a_inverter_VTC_reference_shape.png)
*Figure 8: CMOS inverter voltage-transfer characteristic (reference-guided shape comparison).*

![Switching threshold vs inner-spacer thickness](08_Graphs_and_Visualizations/Fig10b_switching_threshold_paper_values.png)
*Figure 9: Switching threshold ($V_{SP}$) versus inner-spacer thickness $T_{IN}$ (paper values).*

![Normalized propagation delay vs inner-spacer thickness](08_Graphs_and_Visualizations/Fig10c_normalized_TPHL_reference_estimate.png)
*Figure 10: Normalized propagation delay ($t_{PHL}$) versus inner-spacer thickness $T_{IN}$ (reference-guided).*

## 12. Simulation Methodology and Workflow
1. **Structure & Parameterization**: Sentaurus Structure Editor (SDE) + Sentaurus Workbench (SWB).
2. **Physics**: Drift–diffusion transport, thermodynamic model (SHE), density-gradient quantization, and mobility degradation.
3. **Extraction**: Sentaurus Visual (SVisual) for $I_D$–$V_G$ probes and $Y = 0$ thermal cut-planes.

## 13. Results and Observations
- **Actual Sentaurus-Extracted Results**: $I_{ON}$ values (~35–36 µA) across single-$k$, combo-spacer, and $\Delta L$ sweeps; single $Y = 0$ thermal snapshot ($T_{max} = 308.47\text{ K}$, $\text{TotalHeat} = 1.427 \times 10^{13}\text{ W/cm}^3$); single CMOS inverter operating point ($V_{SP} \approx 0.57\text{ V}$, $t_{PHL} \approx 1.76\text{ ps}$).
- **Reference-Guided / Digitized Data**: Comparison curves in `08_Graphs_and_Visualizations/` and `05_Simulation_Results/Reference_guided_simulation_data.xlsx` are explicitly marked as paper-digitized or reference-guided estimates and are not raw Sentaurus exports.

## 14. Tools and Technologies
- **Synopsys Sentaurus TCAD** (Release T-2022.03-SP2): SDE, SWB, SDevice, SVisual
- **Documentation & Data**: Markdown, Microsoft Excel (`.xlsx`), PDF reports

## 15. Limitations and Future Scope
- Complete $I_{OFF}$ extraction at $V_{GS} = 0\text{ V}$ for all sweeps to enable direct $I_{ON}/I_{OFF}$ validation.
- Per-run thermal field extraction ($T_{max}$, $R_{th}$) across all spacer materials and thicknesses.
- Full $T_{IN}$-by-$C_L$ ($0$ to $10^{-13}\text{ F}$) mixed-mode CMOS inverter delay sweep.

## 16. References and Contributors
- **Reference Paper**: R. Liu, X. Li, Y. Sun, and Y. Shi, *"A Vertical Combo Spacer to Optimize Electrothermal Characteristics of 7-nm Nanosheet Gate-All-Around Transistor,"* IEEE Transactions on Electron Devices, vol. 67, no. 6, pp. 2249–2254, June 2020, doi: `10.1109/TED.2020.2988655`.
- **Contributors**:
  - **Yogesh M. Mundle** (`EC23I2016`) — IIITDM Kancheepuram
  - **Harshavardan B.S.** (`EC23I2003`) — IIITDM Kancheepuram

---

### Repository Structure
- [`01_Device_Structure/`](01_Device_Structure/) — Device topology & structure notes
- [`02_SDE_Geometry/`](02_SDE_Geometry/) — SDE geometry scripts (pending)
- [`03_Meshing/`](03_Meshing/) — Meshing configurations (pending)
- [`04_SDevice_Simulation/`](04_SDevice_Simulation/) — SDevice physics & sweep scripts (pending)
- [`05_Simulation_Results/`](05_Simulation_Results/) — Reference-guided dataset (`.xlsx`)
- [`06_SVisual_Analysis/`](06_SVisual_Analysis/) — SVisual extraction scripts (pending)
- [`07_Python_Analysis/`](07_Python_Analysis/) — Python plotting scripts (pending)
- [`08_Graphs_and_Visualizations/`](08_Graphs_and_Visualizations/) — High-resolution comparison graphs
- [`09_Source_Screenshots/`](09_Source_Screenshots/) — Original Sentaurus TCAD screenshots
- [`docs/`](docs/) — Detailed technical documentation
- [`references/`](references/) — Research report and presentation PDFs
