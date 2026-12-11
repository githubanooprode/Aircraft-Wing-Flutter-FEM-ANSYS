# ✈️ Aircraft Wing: Modeling & FEM Simulation to Study Flutter

**Static structural and modal (natural frequency) analysis of an aircraft wing in ANSYS Workbench, with the 3D model built in Siemens Solid Edge.**

Semester project for the course *Simulation of Electromechanical Systems*, Faculty of Mechatronics, Informatics and Interdisciplinary Studies, Technical University of Liberec (TU Liberec). Supervisor: Ing. Josef Novák, Ph.D.

<p align="center">
  <img src="Resources_/Equivalent%20Stress_1.png" width="48%" alt="Von-Mises equivalent stress on the wing"/>
  <img src="Resources_/Screenshot_20221208_100657.png" width="48%" alt="Mode shape of the wing"/>
</p>

---

## 📌 Table of contents
1. [Problem statement](#-problem-statement)
2. [Background: what is flutter?](#-background-what-is-flutter)
3. [Workflow](#-workflow)
4. [Step 1: 3D model in Solid Edge](#step-1-3d-model-in-solid-edge)
5. [Step 2: ANSYS Workbench project](#step-2-ansys-workbench-project)
6. [Step 3: Material](#step-3-material-titanium-alloy)
7. [Step 4: Mesh](#step-4-mesh)
8. [Step 5: Boundary conditions and loads](#step-5-boundary-conditions-and-loads)
9. [Results](#-results)
10. [Discussion and conclusions](#-discussion-and-conclusions)
11. [Repository structure](#-repository-structure)
12. [How to open the project](#-how-to-open-the-project)
13. [Limitations and next steps](#-limitations-and-next-steps)

---

## 🎯 Problem statement

During take-off the wing goes from an angle of attack of 0° on the runway to a positive angle that creates a pressure difference (high pressure below, low pressure above) and generates lift. Once the aircraft leaves the ground, the wings carry the full weight of the aircraft and start to vibrate.

**Objective:** model an aircraft wing and use the finite element method (FEM) to

* find where stress concentrates under load (static structural analysis), and
* compute the first **five natural frequencies and mode shapes** (modal analysis), which are the vibration patterns that can grow into **flutter** and, in the worst case, crack the wing at its root.

The full problem statement is in [`Problem Staemtemet.pdf`](Problem%20Staemtemet.pdf).

## 🌬️ Background: what is flutter?

Flutter is a self-excited vibration where aerodynamic forces, inertial forces and the structure's elasticity couple together. If an external excitation (turbulence, engine vibration, aerodynamic load at a given airspeed) matches one of the wing's **natural frequencies**, resonance can amplify the oscillation until the structure fails.

```mermaid
flowchart LR
    A[Aerodynamic forces] --> V((Wing vibration<br/>at frequency f))
    B[Inertial forces] --> V
    C[Airspeed] --> V
    D[Mass attached to wing] --> V
    V -->|f ≈ natural frequency| R[Resonance]
    R --> F[Flutter → fatigue / failure at wing root]
```

Knowing the natural frequencies early in design lets engineers keep operating excitations away from them (stiffening, mass balancing, damping).

## 🔁 Workflow

```mermaid
flowchart LR
    S[2D airfoil sketch<br/>Solid Edge] --> E[Extrude to 3D wing<br/>Solid Edge]
    E --> I[Export .igs]
    I --> G[Import geometry<br/>ANSYS Workbench]
    G --> M[Material:<br/>titanium alloy]
    M --> Me[Mesh]
    Me --> SS[Static Structural:<br/>supports + pressure loads]
    Me --> MO[Modal:<br/>first 5 modes]
    SS --> R1[Deformation &<br/>von-Mises stress]
    MO --> R2[Natural frequencies<br/>& mode shapes]
```

### Step 1: 3D model in Solid Edge
The airfoil profile is drawn as a 2D sketch on a plane, then extruded to give the wing its span. The part is exported in **IGES (`.igs`)** format so it can be imported into ANSYS.

<p align="center"><img src="Resources_/Screenshot_20221206_203622.png" width="80%" alt="Airfoil sketch in Solid Edge"/></p>

### Step 2: ANSYS Workbench project
Two linked analysis systems share the same engineering data, geometry and model:
**A: Static Structural** (stress and deformation) and **B: Modal** (natural frequencies).

<p align="center"><img src="Resources_/Screenshot_20221206_210447.png" width="55%" alt="ANSYS Workbench project schematic"/></p>

### Step 3: Material (titanium alloy)
| Property | Value |
|---|---|
| Density | 4620 kg/m³ |
| Tensile yield strength | 930 MPa |
| Compressive yield strength | 930 MPa |
| Tensile ultimate strength | 1070 MPa |

<p align="center"><img src="Resources_/Screenshot_20221206_211312.png" width="70%" alt="Titanium alloy properties in ANSYS"/></p>

### Step 4: Mesh
<p align="center">
  <img src="Resources_/Mesh%20of%20Wing.png" width="48%" alt="Wing mesh"/>
  <img src="Resources_/Screenshot_20221205_195406.png" width="48%" alt="Mesh detail"/>
</p>

### Step 5: Boundary conditions and loads
* **Fixed supports (C–G):** the root of the wing, where it attaches to the fuselage.
* **Pressure loads (A, B):** 0.1 Pa applied on two regions of the wing surface.

<p align="center"><img src="Resources_/Screenshot_20221206_212900.png" width="70%" alt="Fixed supports and pressure loads"/></p>

---

## 📊 Results

### Static structural: total deformation and equivalent (von-Mises) stress
* Maximum total deformation: **1.64 × 10⁻⁸ m** for the 0.1 Pa test load.
* Stress accumulates **near the fixed support (wing root)**, which is the joint between wing and fuselage. This is the region most likely to crack if the wing vibrates strongly.

<p align="center">
  <img src="Resources_/Screenshot%202022-12-05%20210241.png" width="48%" alt="Total deformation"/>
  <img src="Resources_/Equivalent%20Stress_1.png" width="48%" alt="Equivalent stress"/>
</p>

> Because this is a linear static analysis, deformation and stress scale linearly with the load. The 0.1 Pa case shows the *distribution*; real flight pressures would be scaled up accordingly.

### Modal analysis: first five natural frequencies

| Mode | Natural frequency |
|:---:|---:|
| 1 | **58.79 Hz** |
| 2 | **240.51 Hz** |
| 3 | **364.83 Hz** |
| 4 | **643.71 Hz** |
| 5 | **1010.1 Hz** |

<p align="center"><img src="Resources_/Screenshot_20221206_220322.png" width="55%" alt="Bar chart of the five natural frequencies"/></p>

### Mode shapes
| Mode 1: 58.79 Hz | Mode 2: 240.51 Hz | Mode 3: 364.83 Hz |
|---|---|---|
| <img src="Resources_/Screenshot_20221208_100407.png"/> | <img src="Resources_/Screenshot_20221208_100452.png"/> | <img src="Resources_/Screenshot_20221208_100621.png"/> |

| Mode 4: 643.71 Hz | Mode 5: 1010.1 Hz |
|---|---|
| <img src="Resources_/Screenshot_20221208_100657.png"/> | <img src="Resources_/Screenshot_20221208_100732.png"/> |

> Modal deformation values are normalized by the solver. They show the *shape* of each vibration mode, not physical amplitudes.

---

## 💡 Discussion and conclusions
* Take-off creates unavoidable vibration in the airframe from momentum gain, change of inertia, air resistance, turbulence and jet engine vibration. Once the aircraft lifts off, the wings carry its full weight.
* The **wing root** is the critical region: both the static stress maximum and the largest bending in the modes are concentrated near the fixed support.
* The **first mode at ≈ 59 Hz** is the most important design value. External excitations near this frequency must be avoided or damped.
* Flutter cannot be eliminated completely, but it can be reduced, for example by changing the wing's mass distribution (mass balancing), increasing stiffness, or adding damping.

---

## 📁 Repository structure
```
Aircraft-Wing-Flutter-FEM-ANSYS/
├── Problem Staemtemet.pdf                       # Task definition
├── Report_Modeling & Simulation of ... .pdf     # Full written report (9 pages)
├── PPT_Modeling & Simulation of ... .pdf        # Presentation slides (19 pages)
├── Resources_/                                  # Screenshots: model, mesh, setup, results
└── Simulation_Wings_Ansys/
    ├── Ready.wbpj                               # ANSYS Workbench project file
    └── Ready_files/                             # Project data: model, mesh, solver results (.rst)
```

## ▶️ How to open the project
1. Install **ANSYS Workbench** (the project was created with ANSYS 2022 R2 Student).
2. Clone the repository:
   ```bash
   git clone https://github.com/githubanooprode/Aircraft-Wing-Flutter-FEM-ANSYS.git
   ```
3. Open `Simulation_Wings_Ansys/Ready.wbpj` in Workbench. Keep the `Ready_files` folder next to it.
4. Double-click **Model** in system A or B to open ANSYS Mechanical and inspect the mesh, boundary conditions and results.

## 🚧 Limitations and next steps
* Pressure loads are a small test value. A next step is to apply realistic lift distribution from aerodynamic data or a CFD (Fluent) run.
* A full flutter prediction needs **fluid–structure interaction** (coupling aerodynamics and structure, e.g. Fluent + Mechanical, or a p-k flutter method), not only modal analysis.
* Add internal structure (spars and ribs) and compare materials (aluminium 2024-T3 vs. titanium) to see how stiffness and mass shift the natural frequencies.
* Mesh convergence study to confirm the frequencies are mesh-independent.

---

**Tools:** Siemens Solid Edge · ANSYS Workbench 2022 R2 (Static Structural, Modal) · FEM

**Author:** Anoop Rode · [Portfolio](https://anoop.base44.app) · [LinkedIn](https://www.linkedin.com/in/anooprode)
