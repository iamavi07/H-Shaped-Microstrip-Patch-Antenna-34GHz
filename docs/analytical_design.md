## Analytical Design

The analytical design of the antenna is carried out to obtain an initial set of dimensions before introducing slot loading and performing full-wave optimization. This step ensures that the design is grounded in fundamental microstrip antenna theory rather than relying purely on simulation-based tuning.

The antenna is designed to resonate at **34 GHz** using a **Rogers RT/Duroid 5880** substrate with a relative permittivity of **εr = 2.2** and a substrate thickness of **1.575 mm**. The initial patch width is estimated using standard microstrip antenna expressions, as it directly influences the input impedance and radiation characteristics. Based on the target frequency and substrate parameters, the calculated patch width provides a suitable starting point for efficient radiation.

The **effective dielectric constant** is then computed to account for fringing fields at the patch edges, which become more significant at millimeter-wave frequencies. Using this value, the effective resonant length of the patch is determined. A correction for the fringing field extension is applied to obtain the physical patch length required to achieve resonance at the desired frequency.

These analytical calculations define the baseline rectangular patch geometry. Once this reference design is established, rectangular slots are introduced to form the H-shaped configuration. The analytical results serve as a guide for selecting reasonable slot dimensions and feed placement, ensuring that subsequent HFSS simulations converge efficiently and the antenna resonates close to the target frequency.
