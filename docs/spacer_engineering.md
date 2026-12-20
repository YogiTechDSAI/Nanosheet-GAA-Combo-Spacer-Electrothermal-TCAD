# Spacer Engineering: Single-k vs. Vertically Wrapped Combo Spacer

## 1. The Single-$k$ Spacer Trade-Off
In 7-nm nanosheet GAA transistors, a single dielectric spacer creates an inherent electrothermal trade-off:
- **High-$\kappa$ dielectrics** (e.g., $\text{HfO}_2$, $\kappa = 22.0$) enhance gate-fringe-induced barrier lowering (GFIBL) and boost $I_{ON}$, but typically suffer from low thermal conductivity, trapping heat in the channel.
- **Low-$\kappa$ / thermally conductive dielectrics** (e.g., $\text{Si}_3\text{N}_4$, $\text{Al}_2\text{O}_3$) facilitate better heat extraction, but offer weaker fringe-field coupling.

## 2. Single-$k$ Spacer Sentaurus Results ($I_{ON}$)
The extracted $I_{ON}$ values for the four single-$k$ spacer materials remain within a narrow range (~35–36 µA) under the current model calibration:

| Spacer Material | Relative Permittivity ($\kappa$) | $I_{ON}$ without SHE (µA) | $I_{ON}$ with SHE (µA) |
| :--- | :---: | :---: | :---: |
| $\text{SiO}_2$ | 3.9 | 35.4083 | 36.0999 |
| $\text{Si}_3\text{N}_4$ | 7.5 | 35.8174 | 34.9472 |
| $\text{Al}_2\text{O}_3$ | 9.0 | 36.3628 | 36.0999 |
| $\text{HfO}_2$ | 22.0 | 36.2946 | 35.5574 |

## 3. Vertically Wrapped Combo-Spacer Architecture
To decouple electrical fringe-field control from thermal dissipation, the reference paper proposes a **vertically wrapped dual-material combo spacer**:
- **Outer Spacer**: $\text{HfO}_2$ (high-$\kappa$) to maintain gate-fringe-field coupling.
- **Inner Spacer**: Thermally conductive dielectric ($\text{SiO}_2$, $\text{Si}_3\text{N}_4$, or $\text{Al}_2\text{O}_3$) with thickness $T_{IN}$ swept from $1\text{ nm}$ to $4\text{ nm}$ while keeping total spacer length $L_{SP} = 5\text{ nm}$.

### Extracted $I_{ON}$ for Inner-Spacer Thickness Sweep ($T_{IN} = 1\text{–}4\text{ nm}$)

| $T_{IN}$ (nm) | $\text{SiO}_2$ $I_{ON}$ (µA) | $\text{Si}_3\text{N}_4$ $I_{ON}$ (µA) | $\text{Al}_2\text{O}_3$ $I_{ON}$ (µA) |
| :---: | :---: | :---: | :---: |
| 1 | 36.0999 | 36.1677 | 35.5574 |
| 2 | 35.9643 | 35.9643 | 36.2356 |
| 3 | 35.7609 | 35.4218 | 36.0321 |
| 4 | 35.6253 | 35.2862 | 35.4218 |

## 4. Effective-Channel-Length Variation ($\Delta L$)
Using the inner-$\text{Si}_3\text{N}_4$ / outer-$\text{HfO}_2$ combo spacer, $\Delta L = L_{eff} - L_G$ was swept across $-3, -1, 0, +1, +3\text{ nm}$:

| $\Delta L = L_{eff} - L_G$ (nm) | $I_{ON}$ (µA) |
| :---: | :---: |
| -3 | 35.7609 |
| -1 | 35.9643 |
| 0 | 36.0321 |
| +1 | 35.6253 |
| +3 | 35.4896 |
