# LAB 54 — Model Notes / ملاحظات النموذج

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

Educational only: not product design, manufacturing, electrical safety, code
compliance, manufacturer data, or component selection. تعليمي فقط: ليس تصميم
منتج ولا تصنيعاً ولا سلامة كهربائية ولا امتثال أكواد ولا بيانات مصنّع.

## Assumptions & limits per section
1. **DC–DC** — ideal switches/diode, CCM formulas; when L < Lcrit the section
   flags DCM and CCM results become approximate. Capacitor ripple ignores ESR
   and ESL. Stresses ignore switching overshoot, ringing and derating.
   Efficiency is only as good as the total losses the user enters (labelled).
2. **Rectifiers** — single-phase values assume resistive load, no smoothing
   capacitor (a capacitor-input filter changes Vdc, ripple and PF completely).
   Thyristor Vdc = Vdc0·cosα assumes continuous conduction and smooth DC
   current; overlap, source inductance and discontinuous conduction are
   neglected. PF ≈ 0.955·cosα is a labelled approximation.
3. **SPWM** — phase-leg voltage vs DC midpoint (±Vdc/2), natural sine–triangle
   comparison sampled at 8192 points/cycle; fundamental/harmonics by DFT of
   that sampled waveform to harmonic 200. Total THD from total RMS and DFT
   fundamental; band THD to h=200. Both are unfiltered. Dead-time error
   |ΔV| ≈ Vdc·td·fc is a labelled approximation; sign depends on current
   polarity. Overmodulation (ma>1) invalidates the linear formula; the DFT
   fundamental is shown instead, bounded by the six-step limit 2Vdc/π.
4. **DC motor** — PM/separately-excited machine, kt = ke in SI, continuous
   chopper current, average voltage Va = D·Vbus. Armature inductance, armature
   reaction, brush drop and saturation neglected. Starting current Va/Ra has
   no current limit — educational only, dangerous on real hardware.
5. **Induction motor** — Kloss torque is a labelled approximation neglecting
   stator resistance and parameter variation with slip/temperature; Tmax is
   inferred assuming the rated point lies on the Kloss curve. V/f assumes
   constant flux below base frequency (stator-resistance boost at low f not
   modelled) and capped voltage above it; torque capability ∝ 1/f in field
   weakening is approximate. Efficiency/PF are user inputs, not computed.
6. **Losses & thermal** — conduction loss Von·Iavg is a labelled approximation
   (waveform and temperature dependence neglected); switching energies are
   user inputs at assumed test conditions. Thermal chain is steady-state,
   single device, no transient impedance and no coupling between devices
   sharing a heatsink.
7. **Magnetics** — uniform flux, constant AL, B = LI/(N·Ae); gradual
   saturation, air-gap fringing, leakage and core loss neglected. Flyback
   power E·f assumes full energy transfer every cycle (ideal DCM). Copper
   loss I²Rdc neglects skin/proximity effects.
8. **Waveform CSV** — strict parser (exact header, 16–20000 rows, strictly
   increasing time, finite decimals, ±1e6 caps, line-numbered rejection, no
   silent normalisation). Power/RMS by trapezoidal integration; fundamental
   and harmonics by trapezoidal DFT correlation at user f1, THD approximate
   to the chosen harmonic cap (2–50). Non-whole-cycle records leak spectrally
   (warned). Built-in sample is synthetic and labelled in UI and exports.

## Default reference values (educational defaults)
Buck 48→12 V, 5 A: D = 0.25, ΔiL = 0.900 A, Lcrit = 9.00 µH, CCM margin
11.11×, efficiency from 3 W entered losses 95.238%. Thyristor bridge at
α = 30°, VLL = 400 V: Vdc = 467.8 V. SPWM Vdc = 400 V, ma = 0.8:
fundamental LL RMS ≈ 195.2 V (DFT), total unfiltered THD ≈ 146.6%.
DC motor: 1747 rpm, efficiency 74.4%. Induction 15 kW: rated torque
98.4 N·m, line current 28.3 A, V/f = 8.00 V/Hz. Thermal: total losses
57.4 W, Tj = 115.5 °C. Magnetics: E = 3.20 mJ, B = 0.200 T. Synthetic
waveform sample: PF = 0.897, THD-I ≈ 7.99% (labelled synthetic).
