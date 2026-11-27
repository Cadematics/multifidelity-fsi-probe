# Multi-Fidelity FSI Benchmark Suite: 3D Cantilevered Sensor Probe in Cross-Flow

A deterministic, Python-orchestrated Fluid-Structure Interaction (FSI) benchmark evaluating a 3D cantilevered sensor probe inside a rectangular air duct across four escalating tiers of mathematical and numerical fidelity:

1. **Tier 1 — Analytical Baseline (`Python` / `NumPy`):** 1D Euler-Bernoulli cantilever beam model with finite-cylinder cross-flow drag correction.
2. **Tier 2 — Coupled 3D Multiphysics (`OpenFOAM` + `CalculiX` + `preCICE`):** Steady incompressible RANS ($k\text{-}\omega$ SST) mapped one-way via `preCICE` onto a 3D `C3D10` linear elastic solid mesh.
3. **Tier 3 — Pure Python Weak-Form / IGA (`Nutils`):** 3D B-spline Isogeometric Analysis (IGA) elasticity solver driven by sampled OpenFOAM surface tractions, including $p$-refinement convergence verification.
4. **Tier 4 — Physics-Informed Surrogate (`PyTorch` / `ONNX`):** Real-time parametric surrogate predicting tip deflection, root von Mises stress, and drag coefficient across varying inlet velocities and probe dimensions.

---

## Reference Problem Specification

| Parameter | Symbol | Value |
| :--- | :--- | :--- |
| **Channel Dimensions** ($W \times H \times L$) | — | $100 \times 100 \times 400\text{ mm}$ |
| **Probe Geometry** (Cylinder with $1\text{ mm} \times 45^\circ$ tip chamfer) | $D_p \times L_p$ | $\varnothing 10\text{ mm} \times 65\text{ mm}$ (mounted at $x = 120\text{ mm}$, $z = 50\text{ mm}$) |
| **Fluid Medium** (Air at $20^\circ\text{C}$) | $\rho_f, \nu$ | $1.204\text{ kg/m}^3$, $1.516 \times 10^{-5}\text{ m}^2/\text{s}$ |
| **Inlet Flow Velocity** | $U_{\text{in}}$ | $35.0\text{ m/s}$ ($Re_D \approx 2.31 \times 10^4$) |
| **Solid Material** (AISI 304 Stainless Steel) | $E, \nu_s, \rho_s$ | $193\text{ GPa}$, $0.29$, $8000\text{ kg/m}^3$ |

---

## Verification Matrix

| Method | Drag Force $F_x$ ($\text{N}$) | Tip Deflection $\delta_{\text{tip}}$ ($\mu\text{m}$) | Root Max Stress $\sigma_{\text{vm}}$ ($\text{MPa}$) | Runtime |
| :--- | :---: | :---: | :---: | :---: |
| **Tier 1:** Analytical Euler-Bernoulli | `TBD` | `TBD` | `TBD` | $<0.01\text{ s}$ |
| **Tier 2:** OpenFOAM + CalculiX (`preCICE`) | `TBD` | `TBD` | `TBD` | `TBD` |
| **Tier 3:** Nutils B-Spline Elasticity (`p=2`) | — *(coupled)* | `TBD` | `TBD` | `TBD` |
| **Tier 4:** ONNX Surrogate Inference | `TBD` | `TBD` | `TBD` | $<1\text{ ms}$ |

---

## Repository Structure

```text
multifidelity-fsi-probe/
├── README.md                  # Benchmark overview, reference physics, and validation results
├── config.yaml                # Single source of truth for geometry, fluid, and material inputs
├── src/
│   ├── tier1_analytical.py    # Euler-Bernoulli + finite-cylinder drag reference model
│   ├── geometry_gmsh.py       # Parametric fluid + solid mesh generator (Gmsh Python API)
│   ├── tier2_precice_fsi.py   # Automates OpenFOAM, CalculiX (*CLOAD), and preCICE execution
│   ├── tier3_nutils_iga.py    # Weak-form B-spline elasticity solver driven by CFD tractions
│   ├── tier4_surrogate.py     # Latin Hypercube sampling + PyTorch/ONNX surrogate training
│   └── postprocess.py         # PyVista metric extraction and cross-tier comparison plots
└── tests/
    └── test_validation.py     # Pytest regression and cross-solver consistency checks
