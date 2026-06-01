# Multiphysics Analysis of Oxygen Transport and Hemodynamics in Procedurally Designed Bio-Scaffolds

> Systems and Biomedical Engineering — Cairo University  
> Supervised by: Prof. Mohammad Rushdi  

---

## Table of Contents

- [Overview](#overview)
- [The Core Problem](#the-core-problem)
- [Scaffold Geometry](#scaffold-geometry)
- [Governing Equations](#governing-equations)
- [Numerical Setup](#numerical-setup)
- [Results](#results)
- [Parametric Optimization](#parametric-optimization)
- [Key Findings](#key-findings)
- [Future Work](#future-work)
- [References](#references)

---

## Overview

Tissue engineering scaffolds are porous 3D structures designed to support cell colonization, extracellular matrix deposition, and functional tissue formation. While their mechanical role is well understood, their architecture — porosity, pore size, and interconnectivity — is equally responsible for determining how oxygen and nutrients reach embedded cells before vascularization is established.

This project tackles a core limitation in scaffold-based tissue engineering: **the inability of diffusion alone to sustain cell viability beyond ~200 µm from a perfused surface**. We address this through a full multiphysics CFD simulation coupling fluid flow with oxygen species transport and Michaelis–Menten cellular consumption kinetics, implemented in ANSYS Fluent on a procedurally generated Voronoi scaffold geometry.

<!-- 📷 INSERT: Title slide image or SEM micrograph of a porous scaffold (used as the presentation cover) -->

---

## The Core Problem

Oxygen transport in engineered tissue constructs is governed by a fundamental diffusion limit. In the absence of vasculature, oxygen must diffuse from the scaffold surface through interstitial fluid to reach cells deeper inside the construct. This process breaks down beyond a critical distance:

| Zone | Distance from flow source | Status |
|---|---|---|
| Well-oxygenated | < 100 µm |  Viable |
| Transitional | 100 – 200 µm |  Risk of hypoxia |
| Hypoxic / Necrotic | > 200 µm |  Cell death |

This "200 µm bottleneck" is the primary clinical barrier to scaling up engineered tissues. Computational modeling replaces costly lab trial-and-error by predicting hypoxic zones before any physical prototype is built.

---

## Scaffold Geometry

The scaffold geometry was generated entirely using **Blender's procedural geometry nodes**, mimicking the stochastic pore architecture of natural bone marrow.

### Pipeline

1. **Voronoi Texture + Color Ramp** — defines the mathematical noise field representing the porous structure
2. **Volume Cube (Integer: 32)** — converts the texture into a high-resolution voxel grid (resolution 32 balances detail vs. performance)
3. **Volume to Mesh** — transforms voxel data into a triangulated surface
4. **Set Shade Smooth + Set Material** — ensures accurate pore curvature for visualization and fluid-wall interaction

### Mesh Cleanup for ANSYS Compatibility

Before export, the geometry was processed to prevent solver failures:

- **Apply Modifier** — freezes procedural nodes into a static mesh
- **Scale Correction** — normalizes dimensions to millimeter scale
- **Mesh Delete Loose** — removes floating artifacts that would cause divergence
- **Merge by Distance** — welds overlapping vertices into a watertight manifold

The final STL was imported into ANSYS SpaceClaim, converted to a solid body, and enclosed in a volumetric fluid domain with explicitly named inlet/outlet surfaces.


<img width="386" height="429" alt="Screenshot 2026-06-01 174421" src="https://github.com/user-attachments/assets/6153c64d-283e-4084-802d-b3edb31fa249" />

<img width="382" height="409" alt="Screenshot 2026-06-01 174442" src="https://github.com/user-attachments/assets/b3dc62ad-c72f-4b09-9886-b197aaeb1948" />

<img width="463" height="463" alt="Screenshot 2026-06-01 174459" src="https://github.com/user-attachments/assets/03d9eab6-ed0b-4ba6-ba2f-6c2933173301" />

<!-- 📷 INSERT: Side-by-side of the three geometry stages shown in the presentation (raw complex model → meshed model → final optimized model) — slide 6/7 -->

---

## Governing Equations

### Fluid Flow

Flow is modeled as steady, incompressible, and laminar. Given the microscopic pore scale and low perfusion velocities, the Reynolds number satisfies Re ≪ 1, reducing the Navier–Stokes momentum equation to the **Stokes (creeping flow)** form:

**Continuity:**

$$\nabla \cdot \mathbf{u} = 0$$

**Momentum (Stokes):**

$$0 = -\nabla p + \mu \nabla^2 \mathbf{u}$$

where $\mathbf{u}$ is the velocity vector, $p$ is static pressure, and $\mu$ is dynamic viscosity.

---

### Oxygen Transport

Oxygen concentration $C$ is governed by a steady convection–diffusion equation with a volumetric consumption sink:

$$\nabla \cdot (-D\nabla C + \mathbf{u}C) = -R(C)$$

where $D$ is the effective diffusion coefficient and $R(C)$ is the cellular oxygen uptake rate.

---

### Michaelis–Menten Consumption Kinetics

Cellular metabolism exhibits saturation behavior — cells have a maximum consumption rate regardless of oxygen abundance. This is captured by:

$$R(C) = \frac{V_{\max} \cdot C}{K_m + C}$$

| Parameter | Symbol | Value | Physical Meaning |
|---|---|---|---|
| Maximum consumption rate | $V_{\max}$ | $0.01\ \text{kg/m}^3\text{s}$ | Max metabolic capacity at abundant O₂ |
| Michaelis constant | $K_m$ | $0.005\ \text{kg/m}^3$ | O₂ concentration at half-maximal uptake |

The nonlinearity introduced by this term requires source linearization during the iterative solve.

---

## Numerical Setup

### Material Properties

| Property | Value | Notes |
|---|---|---|
| Fluid density $\rho$ | $\approx 1000\ \text{kg/m}^3$ | Volume-weighted mixing law |
| Dynamic viscosity $\mu$ | $0.001\ \text{kg/(m·s)}$ | Plasma viscosity at 37°C |
| O₂ diffusivity $D$ | $2 \times 10^{-9}\ \text{m}^2/\text{s}$ | Standard diffusion of O₂ in water |
| Species | O₂ (solute) + H₂O (solvent) | — |

### Boundary Conditions

| Boundary | Condition | Value |
|---|---|---|
| Inlet velocity | Uniform | $0.0005\ \text{m/s}$ (baseline) |
| Inlet O₂ mass fraction | Uniform | $Y_{O_2} = 0.05$ (5%) |
| Outlet | Pressure outlet | $0\ \text{Pa}$ (gauge) |
| Scaffold walls | No-slip | $\mathbf{u} = 0$ |

> **Note:** Governing equations use concentration $C$; CFD uses mass fraction $Y_{O_2}$. They relate as $C = \rho Y_{O_2}$.

### Solver Settings

- **Solver:** Pressure-based, steady-state
- **Viscous model:** Laminar
- **Species relaxation factor:** 0.5
- **Pressure / momentum relaxation:** 0.3
- **Initialization:** Hybrid

---

## Results

### Velocity Distribution

The flow field is highly heterogeneous. Fluid accelerates through open pore channels, reaching a peak velocity of **1.91 m/s** in the narrowest throats, while velocities drop to zero at solid–fluid interfaces. Critically, no dead zones were observed — consistent flow patterns confirm uniform convective nutrient delivery across the scaffold.


<img width="691" height="511" alt="Screenshot 2026-06-01 175419" src="https://github.com/user-attachments/assets/282fe6cd-4dc3-47f2-b0c4-78c12b5f7078" />

---

### Pressure Distribution

A smooth, approximately linear pressure gradient was observed from inlet to outlet:

- **Inlet pressure:** ~3.99 Pa
- **Outlet pressure:** 0 Pa (gauge)
- **Total pressure drop:** ~5.00 Pa

The low drop confirms high scaffold permeability and validates the Darcy-like behavior assumed for this pore architecture.


<img width="726" height="574" alt="Screenshot 2026-06-01 175654" src="https://github.com/user-attachments/assets/2788aaeb-b4e9-4b43-9768-a9b1e7f91541" />

---

### Oxygen Concentration Distribution

Oxygen mass fraction is highest near the inlet and decays progressively as flow penetrates deeper into the scaffold. Two zones are clearly distinguishable:

- **Red zone (inlet face):** $Y_{O_2} \approx 0.05$ — well-nourished cells
- **Blue zone (core/outlet):** $Y_{O_2} \rightarrow 0$ — oxygen-depleted, high necrosis risk

The gradient is a direct consequence of the interplay between low-velocity laminar flow, molecular diffusion, and volumetric consumption.

<img width="845" height="381" alt="Screenshot 2026-06-01 175957" src="https://github.com/user-attachments/assets/8c4dc922-6fcc-4972-968c-82edc4fede18" />

---

## Parametric Optimization

A sensitivity study was conducted across 9 simulation cases, varying inlet velocity and $V_{\max}$:

| Case | Inlet Velocity (m/s) | $V_{\max}$ (kg/m³·s) | Avg O₂ Conc. | Avg WSS (Pa) | Static Pressure (Pa) |
|------|----------------------|----------------------|--------------|--------------|----------------------|
| 1 | 0.0005 | 5×10⁻⁵ | 0.04977 | 0.002390 | 0.05889 |
| 2 | 0.001 | 5×10⁻⁵ | 0.04988 | 0.004882 | 0.11840 |
| 3 | 0.002 | 5×10⁻⁵ | **0.04994** | 0.009827 | 0.23706 |
| 4 | 0.0005 | 1×10⁻⁴ | 0.04953 | 0.002390 | 0.05890 |
| 5 | 0.001 | 1×10⁻⁴ | 0.04976 | 0.004882 | 0.11841 |
| 6 | 0.002 | 1×10⁻⁴ | 0.04988 | 0.009827 | 0.23707 |
| 7 | 0.0005 | 2×10⁻⁴ | 0.04907 | 0.002390 | 0.05891 |
| 8 | 0.001 | 2×10⁻⁴ | 0.04952 | 0.004883 | 0.11842 |
| 9 | 0.002 | 2×10⁻⁴ | 0.04975 | 0.009828 | 0.23708 |

### Key Observations

**Oxygen concentration** increases strongly with inlet velocity — convective transport is the dominant delivery mechanism. For a fixed velocity, lower $V_{\max}$ (less cellular consumption) yields higher retained O₂.

**Wall shear stress (WSS)** scales almost entirely with inlet velocity. $V_{\max}$ has negligible influence on near-wall velocity gradients, confirming that flow kinematics and reaction kinetics are decoupled at this scale.

**Static pressure** increases linearly with velocity, consistent with laminar flow behavior. No coupling between reaction kinetics and hydraulic resistance was observed.


<img width="562" height="408" alt="Avg O2 concentration heatmap" src="https://github.com/user-attachments/assets/09cce9ed-b885-4378-bacf-2035b775aceb" />

<img width="592" height="417" alt="Avg WSS" src="https://github.com/user-attachments/assets/18819036-0517-46e1-9ccf-098eae49313b" />

<img width="604" height="389" alt="Static pressure" src="https://github.com/user-attachments/assets/b0bef084-30ec-46bb-ab95-f5aacdebc569" />

### Optimal Operating Point

The highest O₂ concentration occurs at maximum velocity + minimum $V_{\max}$, but this also maximizes WSS — which can detach or damage cells. A balanced operating point:

$$v_{\text{inlet}} = 0.001\ \text{m/s}, \quad V_{\max} = 5 \times 10^{-5}\ \text{kg/(m}^3\text{s)}$$

At this condition, oxygen availability remains near its peak while WSS is reduced by more than half relative to the highest-velocity case. This is the most physiologically safe perfusion regime for this scaffold design.

---

## Key Findings

1. **Spatial gradients are inevitable** — oxygen is always richest near the inlet and depletes with depth, creating a "rich vs. poor" nutrient map that mirrors the 200 µm biological limit.

2. **Convection dominates delivery** — increasing perfusion velocity is the most effective lever for improving O₂ availability, but carries a WSS cost.

3. **Reaction kinetics don't affect flow** — $V_{\max}$ influences concentration fields but has no measurable impact on pressure or shear stress, confirming clean physics decoupling.

4. **The Voronoi architecture is highly permeable** — a pressure drop of only ~4–5 Pa across the domain confirms the design's suitability for low-energy bioreactor perfusion.

5. **An optimal perfusion window exists** — the tradeoff between O₂ delivery and mechanical cell loading can be navigated computationally, avoiding the need for iterative physical experiments.

---

## Future Work

- **Physics-Informed Neural Networks (PINNs):** Embedding the Navier–Stokes and convection–diffusion equations directly into a neural network training loop to achieve near-real-time prediction of oxygen fields and enable dynamic bioreactor control.

- **High-Fidelity Micro-Architecture Modeling:** Using high-performance computing (HPC) with Immersed Boundary Methods (IBM) to simulate transport within full-resolution Voronoi scaffolds that replicate natural bone architecture at a 1:1 scale, enabling pore-scale analysis of mechanotransduction.

---

## References

[1] T. Fiedler et al., "A comparative study of oxygen diffusion in tissue engineering scaffolds," *J. Mater. Sci.: Mater. Med.*, vol. 25, no. 11, pp. 2573–2578, 2014.

[2] T. Van Cleynenbreugel, J. Schrooten, H. Van Oosterwyck et al., "Micro-CT-based screening of biomechanical and structural properties of bone tissue engineering scaffolds," *Med. Biol. Eng. Comput.*, vol. 44, pp. 517–525, 2006.

[3] X. Zhao, J. Yan, Y. Wang, and G. Chen, "A high-similarity modeling method for low-porosity porous material and its application in bearing cage self-lubrication simulation," *Materials*, vol. 14, no. 18, p. 5449, 2021.

---

*Cairo University — Systems and Biomedical Engineering Department*
