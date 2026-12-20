# 04_SDevice_Simulation

This directory is reserved for Synopsys Sentaurus Device (`sdevice`) physics and sweep command files (`*_des.cmd`), including single-k spacer, wrapped combo-spacer, effective-channel-length ($\Delta L$), and mixed-mode CMOS inverter simulations.

## Status
- **Pending**: Original `sdevice` command files and Sentaurus Workbench (`swb`) parameter files are not included in the current upload.
- **Physical Models Used**: Drift–diffusion transport, thermodynamic model for lattice temperature (Self-Heating Effect), density-gradient quantization, and mobility degradation models. See [`docs/simulation_methodology.md`](../docs/simulation_methodology.md) for details.
