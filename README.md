# Design and Simulation of an H-Shaped Microstrip Patch Antenna at 34 GHz

## Overview
This repository presents the design and full-wave electromagnetic simulation of an **H-shaped slot-loaded microstrip patch antenna** operating at **34 GHz in the Ka-band**. The antenna is intended for compact millimeter-wave wireless applications such as short-range high-capacity links and emerging 5G/6G front-end modules.

The design is carried out using a combination of **classical analytical models** and **ANSYS HFSS full-wave simulations**. Slot-loading is employed to modify the surface current distribution of a conventional rectangular microstrip patch, resulting in **enhanced impedance bandwidth** while maintaining a compact physical footprint.

This work was developed as part of an **M.Tech term project in Communication Engineering and Networks** and focuses on accurate electromagnetic modeling, solver configuration, and result interpretation rather than fabrication.

---

## Motivation
At millimeter-wave frequencies, conventional rectangular microstrip patch antennas suffer from:
- Narrow impedance bandwidth  
- Increased sensitivity to dimensional tolerances  
- Performance degradation due to substrate and conductor losses  

Slot-loaded patch geometries offer an effective and fabrication-friendly approach to address these limitations. The **H-shaped configuration**, formed by introducing two symmetrical rectangular slots in the radiating patch, extends the effective current path and alters the reactive behavior of the antenna, leading to improved impedance matching and bandwidth.

---

## Design Summary

| Parameter | Value |
|--------|-------|
| Operating Frequency | 34 GHz |
| Frequency Band | Ka-band |
| Substrate | Rogers RT/Duroid 5880 |
| Relative Permittivity (εr) | 2.2 |
| Substrate Thickness | 1.575 mm |
| Resonant Frequency | 34.3 GHz |
| –10 dB Bandwidth | 33.60 – 35.14 GHz |
| Bandwidth | ~1.54 GHz |
| Peak Realized Gain | ~6 dBi |
| Radiation Efficiency | >85% |
| Feeding Method | Microstrip line (50 Ω) |

---

## Design Methodology

1. **Analytical Pre-Design**
   - Initial patch dimensions are calculated using the **Transmission Line Model** and **effective dielectric constant** approximations.
   - Fringing field effects and resonant length correction are estimated using standard Hammerstad formulations.

2. **Slot-Loaded Geometry Formation**
   - Two symmetrical rectangular slots are introduced to form an H-shaped radiating patch.
   - Slot dimensions and placement are selected to extend the surface current path without increasing antenna size.

3. **HFSS Modeling**
   - The antenna is modeled in **ANSYS HFSS (Driven Modal Solver)**.
   - Rogers RT/Duroid 5880 substrate and copper conductors are assigned with accurate material properties.
   - A wave port is used to excite the microstrip feedline.
   - Radiation boundaries are applied using an airbox with λ₀/4 clearance.

4. **Meshing and Optimization**
   - Global mesh constraint of approximately λ₀/10 at 34 GHz.
   - Local mesh refinement around slots and feedline.
   - Adaptive meshing is performed until S-parameter convergence is achieved.
   - Parametric sweeps are carried out for slot dimensions, patch length, and feed position.

---

## Simulation Environment

- **Software:** ANSYS HFSS 2024  
- **Solution Type:** Driven Modal  
- **Frequency Sweep:** 30 – 38 GHz  
- **Boundary Condition:** Radiation (airbox)  
- **Port Type:** Wave Port (50 Ω)  
- **Mesh Strategy:** Adaptive with local refinement at high-current regions  

---

## Key Results

- Clear resonance observed at **34.3 GHz** with strong impedance matching.
- –10 dB impedance bandwidth of approximately **1.54 GHz**, significantly wider than a conventional rectangular patch of similar size.
- VSWR remains between **1.2 and 1.8** across the operating band.
- Smith Chart confirms impedance convergence close to **50 Ω** at resonance.
- Gain performance is stable across the Ka-band, suitable for compact millimeter-wave links.

---

## Repository Structure

H-Shaped-Microstrip-Patch-Antenna-34GHz/
│
├── README.md
├── docs/ # Design notes and methodology
├── hfss/ # HFSS project file (.aedt)
├── figures/ # Exported plots and geometry images
├── data/ # Exported CSV data (S11, gain, VSWR)
├── report/ # Project report (PDF)
├── references/ # Reference papers and datasheets
└── LICENSE


> Note: HFSS auto-generated solver files (`.aedtresults`, mesh databases, and solution folders) are intentionally excluded, as they are regenerated automatically by the solver.

---

## Reproducibility Notes
- The provided HFSS project file contains the complete geometry, materials, boundary conditions, and solution setup.
- Users may re-run simulations to regenerate meshes and results depending on HFSS version and system configuration.
- Minor frequency shifts may occur due to meshing differences or solver settings.

---

## Future Work
- Fabrication and experimental validation using VNA and far-field measurements  
- Extension to 2×2 or 4×4 antenna arrays for higher gain  
- Integration of corporate feeding or beam-steering networks  
- Tolerance and manufacturing variation analysis  
- Exploration of broadband or multiband slot configurations  

---

## References
Key references used during the design and analysis include standard antenna textbooks and peer-reviewed literature:
- C. A. Balanis, *Antenna Theory: Analysis and Design*
- D. M. Pozar, *Microwave Engineering*
- Rogers Corporation, RT/Duroid 5880 Datasheet
- IEEE Transactions on Antennas and Propagation

A detailed list is available in the project report.

---

## Author
**Avinash Tanti**  
M.Tech – Communication Engineering and Networks  

---

## License
This project is shared for academic and research purposes.  
Refer to the LICENSE file for usage and redistribution terms.
