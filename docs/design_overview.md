## Design Overview

This project focuses on the design of a compact **H-shaped microstrip patch antenna** intended to operate around **34 GHz in the Ka-band**. The antenna is implemented on a **Rogers RT/Duroid 5880** substrate (εr = 2.2, low loss tangent), which is well suited for millimeter-wave designs where dielectric losses and fabrication tolerances play a critical role.

The design process starts with **classical microstrip antenna theory**, using the Transmission Line and Cavity models to estimate the initial patch dimensions. These calculations provide a reliable baseline for resonance and help account for effective dielectric constant and fringing field effects before moving to full-wave simulation.

To address the narrow bandwidth limitation of a conventional rectangular patch at high frequencies, two symmetric rectangular slots are introduced into the radiating patch, forming an **H-shaped geometry**. The slots modify the surface current distribution and effectively increase the electrical path length, resulting in improved impedance bandwidth without increasing the overall antenna size.

The antenna is fed using a **microstrip line designed for 50 Ω matching** and modeled in **ANSYS HFSS** with accurate material definitions, boundary conditions, and adaptive meshing. Key parameters such as slot dimensions and feed position are optimized through parametric sweeps to align the resonance and achieve good impedance matching. This design approach keeps the structure simple, reproducible, and suitable for practical Ka-band antenna applications.
