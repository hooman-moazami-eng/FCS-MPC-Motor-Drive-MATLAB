# FCS-MPC-Motor-Drive-MATLAB

**MATLAB Coder-compatible (`%#codegen`)** multi-rate **Finite Control Set Model Predictive Control (FCS-MPC)** and **nonlinear Active Disturbance Rejection Control (ADRC)** building blocks from my M.Sc. thesis:

> **"Torque and Magnetic Flux Control of Induction Motor by Predictive Method"**
> Hooman Moazami · Imam Khomeini Maritime University (September 2024)
> Supervisor: Dr. Hamid Malekizadeh · Advisor: Dr. Ehsan Moradi

> **Disclosure:** This repository covers my completed M.Sc. induction-motor thesis. Source scripts for my separate **PMSM load-torque observer** manuscript (*under review* at *Iranian Journal of Marine Science and Technology*) are withheld until publication.

## Induction Motor Parameters (Nominal)
| Parameter | Symbol | Value |
|---|---|---|
| Stator resistance | $R_s$ | $5.277\,\Omega$ |
| Rotor resistance | $R_r$ | $5.18\,\Omega$ |
| Stator / Rotor inductance | $L_s, L_r$ | $0.48\,\text{H}$ |
| Magnetizing inductance | $L_m$ | $0.43\,\text{H}$ |
| Pole count | $P$ | 4 ($p_p = 2$) |
| Flux reference | $\phi_{\text{ref}}$ | $0.9\,\text{Wb}$ |

## Control Modules (`src/`)
### 1. Predictive Torque & Flux Core (`src/fcs_mpc/`)
- **`fcs_mpc_im_core.m`** ($T_s = 100\,\mu\text{s}$): Evaluates 7 candidate VSI voltage vectors and minimizes
  $$J(k) = |T_{\text{ref}} - T(k)| + 5\,|0.9 - |\phi(k)||$$
- **`stator_flux_euler.m`** ($T_s = 10\,\mu\text{s}$): Forward-Euler stator flux linkage estimator in the $\alpha\beta$ frame.
- **`vsi_gate_lookup.m`**: 7×6 gate switching lookup table for a 2-level three-phase Voltage Source Inverter.
- **`vab_vbc_to_vabc.m`**: Line-to-line voltage reconstruction to three-phase quantities via $\alpha\beta$ transformation.
- **`state_latch_init.m`**: Initialization/previous-state latch helper (`ts == 0`).

### 2. Nonlinear ADRC Blocks (`src/adrc_outer_loop/`)
- **`adrc_td_fst.m`** ($h = 10\,\mu\text{s}$): Optimal-synthesis Tracking Differentiator (`fst`, $r = 1200, h_0 = 0.01$).
- **`adrc_eso_fal.m`** ($h = 1\,\mu\text{s}$): Nonlinear Extended State Observer (`fal`, $\alpha = 0.5, \delta = 2, b = 600$).
- **`adrc_nlc_fal.m`**: Nonlinear state-error feedback control law (`fal`, $\alpha_2 = 0.75, \delta_2 = 2, \beta_3 = 1000$).

*(Note: Original Simulink MATLAB Function block names `ESO`, `TD`, and `lambda` were disambiguated into descriptive filenames so all scripts can coexist cleanly on the MATLAB path.)*

## Author
- **Hooman Moazami** · [ORCID](https://orcid.org/0009-0006-5404-8909) · [LinkedIn](https://www.linkedin.com/in/hooman-moazami-92229229b) · hoomanmoazami@gmail.com
