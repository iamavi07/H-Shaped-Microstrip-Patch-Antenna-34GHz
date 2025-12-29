## HFSS Modeling

The antenna is modeled and analyzed using **ANSYS HFSS**, which provides full-wave electromagnetic simulation capabilities suitable for millimeter-wave designs. The HFSS model closely follows the analytical dimensions, with refinements applied to account for high-frequency effects and practical feeding considerations.

The modeling process begins with the creation of the **substrate block**, assigned with Rogers RT/Duroid 5880 material properties, followed by the placement of a **copper ground plane** on the bottom surface. The radiating patch is defined on the top surface of the substrate, and two identical rectangular slots are etched symmetrically into the patch to realize the H-shaped geometry. A microstrip feedline is connected to the patch and dimensioned to achieve **50 Ω impedance matching**.

An **air box** is placed around the antenna structure with sufficient clearance (approximately λ₀/4) to minimize boundary reflections, and a **radiation boundary** is assigned to its outer surfaces. The feed is excited using a **wave port**, positioned to accurately model power injection into the microstrip line.

To ensure reliable results at 34 GHz, **adaptive meshing** is employed with finer mesh refinement around the slots and feedline regions, where strong field variations occur. The simulation is iterated until S-parameter convergence is achieved. This modeling approach ensures accurate prediction of resonance behavior, impedance matching, and radiation performance before moving on to result analysis.
