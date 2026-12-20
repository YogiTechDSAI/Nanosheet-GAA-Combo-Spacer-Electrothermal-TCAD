# Electrothermal Analysis

## 1. Self-Heating Effect (SHE) in Nanosheet GAA
In 3D nanosheet GAA transistors, the silicon channels are surrounded by gate oxide and spacer dielectrics with much lower thermal conductivity than bulk silicon. Under on-state bias ($V_{GS} = V_{DS} = 0.7\text{ V}$), Joule heating concentrates near the channel–drain extension region, elevating the lattice temperature ($T_{max}$).

## 2. Sentaurus Visual Thermal-Field Observation
A Sentaurus Visual cut-plane at $Y = 0$ was inspected for `TotalHeat` and `LatticeTemperature`:
- **Maximum Observed Lattice Temperature ($T_{max}$)**: **308.47 K**
- **Total Heat (`TotalHeat`)**: **$1.427 \times 10^{13}\text{ W}\cdot\text{cm}^{-3}$**

> **Data Provenance Note**: This is a single reported thermal-field snapshot from the available Sentaurus TDR run, not a complete material-by-material or thickness-sweep thermal dataset.

## 3. Reference-Guided Thermal Trends
In the reference IEEE paper (Liu et al., 2020), increasing spacer thermal conductivity ($k_{th}$) reduces both $T_{max}$ and thermal resistance $R_{th} = (T_{max} - T_{amb}) / (V_{DD} \times I_{ON})$. For the wrapped combo spacer, replacing $\text{SiO}_2$ with higher-thermal-conductivity inner spacers ($\text{Si}_3\text{N}_4$ or $\text{Al}_2\text{O}_3$) and increasing $T_{IN}$ from $1\text{ nm}$ to $4\text{ nm}$ lowers $T_{max}$ and $R_{th}$ in the reference-guided curves.
