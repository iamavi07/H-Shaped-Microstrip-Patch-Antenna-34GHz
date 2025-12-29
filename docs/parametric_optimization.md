## Parametric Optimization

After establishing a stable HFSS model, parametric optimization is performed to fine-tune the antenna performance around the target frequency of **34 GHz**. Since millimeter-wave designs are highly sensitive to small dimensional changes, controlled parameter sweeps are essential to achieve accurate resonance and impedance matching.

The primary optimization variables include the **slot length**, **slot width**, **patch dimensions**, and **feed position**. Slot dimensions are varied to study their effect on surface current distribution and impedance bandwidth, while minor adjustments to the patch length are used to precisely align the resonant frequency. The feed position and feedline width are also tuned to improve matching with the 50 Ω input.

For each parametric sweep, key performance metrics such as **S11**, impedance behavior, and resonance shift are monitored. Only one parameter is varied at a time to clearly understand its individual impact on antenna performance. This systematic approach helps avoid over-tuning and ensures the final geometry remains physically meaningful and fabrication-ready.

The optimized parameter set is selected based on strong impedance matching, stable resonance near 34 GHz, and consistent behavior across the operating band. This optimization process confirms the effectiveness of slot loading and ensures that the final antenna design meets the intended Ka-band performance requirements.
