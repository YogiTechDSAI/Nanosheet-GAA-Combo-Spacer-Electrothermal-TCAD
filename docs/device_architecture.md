# Device Architecture: Three-Stacked 7-nm Nanosheet GAA Transistor

## 1. Overview
The simulated device is a **three-stacked nanosheet Gate-All-Around (GAA) transistor** targeting the 7-nm technology node, based on the reference structure of R. Liu et al. (*IEEE Transactions on Electron Devices*, June 2020). In a nanosheet GAA architecture, the gate electrode completely surrounds three vertically stacked silicon channels, providing superior electrostatic control and a scalable effective channel width compared to FinFETs.

## 2. Structural Regions
- **Channels**: Three vertically stacked silicon nanosheets, each with width $W_{NS} = 20\text{ nm}$ and thickness $T_{NS} = 5\text{ nm}$.
- **Gate Stack**: TiN metal gate with physical gate length $L_G = 12\text{ nm}$ and effective oxide thickness $\text{EOT} = 1\text{ nm}$.
- **Spacers**: Total spacer length $L_{SP} = 5\text{ nm}$ positioned between the gate and the source/drain extensions. Investigated in both single-$k$ ($\text{SiO}_2$, $\text{Si}_3\text{N}_4$, $\text{Al}_2\text{O}_3$, $\text{HfO}_2$) and vertically wrapped combo-spacer configurations.
- **Source / Drain**: Extension length $L_{SD} = 13\text{ nm}$ with tungsten (W) contacts connected to the first metal layer (M0).
- **Substrate / Bulk**: Bulk thickness $T_{\text{Bulk}} = 100\text{ nm}$ with a P-type ground-plane isolation region.

## 3. Reference Device Dimensions and Parameters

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

## 4. Electrothermal Relevance of the Geometry
While the 3D gate-all-around geometry maximizes electrostatic integrity, it restricts heat dissipation from the silicon channels. Joule heating concentrates near the channel–drain extension region, raising lattice temperature (Self-Heating Effect, SHE). Because the spacer sits directly between the gate and the source/drain, its dielectric permittivity ($\kappa$) and thermal conductivity ($k_{th}$) jointly govern both gate-fringe electrostatics and the thermal conduction path.
