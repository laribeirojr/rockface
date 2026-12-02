# RockFace Tempo: thermochronology

## What it is for

Vitrinite and borehole temperatures tell how hot the rocks are and the hottest they have been. Apatite tells
**when**: its fission tracks shorten and vanish between about 60 and 110 °C, and its helium leaks out between about
40 and 80 °C. The **Thermochronology** tab predicts, along the model's own thermal history, what the laboratory should
have measured at each sample, and sets it beside what it did measure:

* **Apatite fission tracks** — the age and the lengths of the tracks projected on the c-axis, by the annealing model
  of Ketcham et al. (2007), with the kinetics of the grains from Dpar.
* **Apatite (U-Th)/He** — the age of each grain from its radius, U and Th, with the helium diffusion of the radiation
  damage model RDAAM (Flowers et al. 2009) or of Durango apatite (Farley 2000).
* **Calibration** — the ages and lengths join the thermal calibration table, so the heat flow is fitted to them (alone
  or with temperatures and reflectances) and the Bayesian calibration uses them.

## Before you start

* A **1D model at a well** that runs (*RockFace Tempo: temperature and maturity*).
* **Samples of that well with a depth** and, in **Analyses** of a description (*Analyses and analysis requests*):
  * **Apatite fission tracks** — central age and its 1σ (Ma), the mean length projected on the c-axis (MTL) and its
    standard deviation, Dpar (µm, 5.5 M HNO₃), the numbers of grains and lengths, and the lengths themselves in the
    table (µm, c-axis projected);
  * **Apatite (U-Th)/He** — one row per grain: name, age corrected for α-ejection and its 1σ (Ma), U and Th (ppm) or
    eU, the radius of the equivalent sphere (µm) and Ft (computed when empty).
* No analyses yet? **ILLUSTRATIVE basin** in the toolbar, then **ILLUSTRATIVE analyses** on this tab: five invented
  samples of the well ILLUSTRATIVE-T1, each with an AFT analysis (100 lengths) and three He grains.

## Step by step

1. **Thermochronology** tab, **Model**: a 1D model at a well. The table lists the samples by depth: TVDSS, the age of
   the rock in the model, the hottest temperature of its cell, the AFT age, the MTL and the mean He age beside the
   model's. The table below lists the He grains with eU, radius, Ft, the age and the model's age.
2. **How the model reads the grains**: leave **Provenance age** empty if the grains arrived without tracks and helium
   (reset), or give an age (Ma) to hold them at the temperature of the deposition since then — a simple stand-in for
   their detrital history. **Helium diffusion**: RDAAM or Durango apatite. **Apply**.
3. The text below reports the misfit by kind (mean difference, RMS and χ²) and the checks: an age older than its rock
   while the grains are taken as reset, an age more than 2σ from the model.
4. **Use in the calibration** writes the rows (AFT ages, MTLs, one row per He grain) into the calibration table; written
   again, they replace the earlier ones and the other rows stay. **Fit the heat flow** writes them and fits the heat
   flow factor to the whole table (saved). The table is also used by **Temperature and maturity → Calibrate** and
   **Uncertainty and risk → Calibration**.
5. The plots: **Thermochronology against depth**, **Track lengths of a sample**, **A sample through the annealing
   zones** and **He ages against eU** (choose the sample beside them). **CSV…** writes both tables.

## How it works

* **Annealing.** The reduced length r = l/l0 of the most resistant apatite after t seconds at T kelvin follows the
  fanning curvilinear fit of Ketcham et al. (2007) to c-axis projected lengths: (1/r − 1)^α = C0 + C1·(ln t −
  C2)/(ln(1/T) − C3), with C0 = 0.39528, C1 = 0.01073, C2 = −65.12969, C3 = −7.91715 and α = 0.04672. The sample's
  apatite anneals faster: r = ((r_mr − r_mr0)/(1 − r_mr0))^κ, κ = 1.04 − r_mr0, r_mr0 = 0.84·((4.58 − Dpar)/2.98)^0.21
  (0.83 without Dpar).
* **A history.** The thermal history of the sample's cell is cut into steps of at most 1 °C. The tracks born in each
  step are annealed step after step: at each new temperature the time that would give their present length (the
  equivalent time) is found and the step's duration added.
* **Age and lengths.** Each population's length gives a track density (1.600·r − 0.600 above r = 0.765, 9.205·r² −
  9.157·r + 2.269 below; Ketcham et al. 2000); the age is the sum of density × duration over 0.893, the density of the
  age standard. The length distribution sums one normal curve per population about r·l0 (l0 = 16.10 + 0.205·Dpar µm,
  Carlson et al. 1999, or 16.62 µm), spread σ = 0.00615·l² − 0.177194·l + 1.829975 µm, without tracks shorter than
  7.31 µm.
* **Helium.** Helium made by U and Th diffuses out of a sphere of the grain's radius: 60 shells of equal thickness,
  implicit in time, the surface at zero. RDAAM: D/a² = (D0L/a²)·e^(−EL/RT) / ((ψ·e + ω·e³)·e^(Etrap/RT) + 1) with
  ln(D0L/a²) = 9.733 s⁻¹ for 60 µm, EL = 122.3 and Etrap = 34 kJ/mol, ψ = 10⁻¹³ cm², ω = 10⁻²² cm⁶ (parameter set 2
  of Flowers et al. 2009), e the damage of α-decay counted as fission tracks and annealed like them (r_mr0 = 0.83).
  Durango apatite: Ea = 138 kJ/mol, D0 = 10^1.5 cm²/s (Farley 2000). The model's age is compared with the measured
  age corrected for α-ejection; Ft of a sphere (Farley et al. 1996) when the laboratory gave none. eU = U + 0.235·Th.
* **Calibration rows.** AFT age with its 1σ (else 10 %), MTL with the standard error of the mean (SD/√n, at least
  0.15 µm; else 0.2 µm), each He grain with its 1σ (else 10 %).

## What was checked

* **The annealing equation against an independent fit**: the 2007 model and the fit of Ketcham et al. (1999) for the
  resistant B2 apatite give r = 0.910 and 0.909 after 1 hour at 300 °C, 0.841 and 0.848 after 10 Myr at 100 °C,
  0.941 and 0.934 after 100 Myr at 20 °C; the equivalent time gives back the length it came from.
* **Fission tracks**: cooled fast 100 Myr ago and kept at 20 °C, age 98.2 Ma, MTL 15.35 µm, spread 0.58 µm; after
  90 Myr at 75 °C, 62.3 Ma, 12.91 µm and 1.30 µm; cooling at 10 °C/Myr closes the system at 103 °C.
* **Helium**: a 60 µm grain cooling at 10 °C/Myr from 120 °C closes at 70.5 °C with Durango kinetics (70 °C in Farley
  2000 and Flowers et al. 2009); with RDAAM, 58.5 °C at 28 ppm eU and 63.1 °C at 150 ppm (Flowers et al. report
  62 °C at 28 ppm with their program: a difference of about 3.5 °C we have not resolved). After 90 Myr at 60 °C,
  RDAAM ages of 9.0, 27.2 and 81.1 Ma at 5, 28 and 150 ppm eU (the radiation damage trend), Durango 18.2 Ma whatever
  the eU. A grain kept cold keeps all its helium (49.9 of 50 Ma); Ft = 0.63 for a 40 µm sphere; an age gives back its
  helium exactly.
* **ILLUSTRATIVE analyses** (the model's own history, provenance at 180 Ma): the model's AFT ages fall from 178.7 Ma
  at 2450 m to 147.5 Ma at 3940 m (80.5 °C today), the MTL from 15.36 to 13.78 µm; one He grain of 12 ppm eU at
  3700 m is 62 Ma while the others are near 160–175 Ma. With the drawn scatter: MTL within 0.10 µm RMS, χ² 1.36 for
  the AFT ages and 0.68 for the He ages; one AFT age 2.2σ off is reported.
* **The heat flow from thermochronology alone**: put off to 0.8 of the model's, the AFT ages and lengths bring it back
  to 0.996, the He grains to 1.001, both to 1.001.

## From a script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
m.example_thermochronology()                               # ILLUSTRATIVE analyses of its well
print(m.thermochron_settings())                            # provenance age, helium model
for s in m.thermochronology():
    print(s["name"], s["tvdss"], s["aft"]["age"], s["aft"]["mtl"], [g["age"] for g in s["grains"]])
c = m.compare_thermochronology()
print(c.rows(), c.misfit(), c.checks())
m.set_thermochron(he_model="farley2000")                   # or source_age_ma=None for reset grains
print(m.fit_thermochronology())                            # the rows into the table, the heat flow fitted
m.thermochron_plot(c, "eu.pdf", "tc_eu", sample="ILL-T1-TC-04")

import rockface.api as rf
import numpy as np
r = rf.tempo.thermochron.aft(np.array([20.0, 0.0]), np.array([200.0, 0.0]), dpar=2.0)
print(r["age_ma"], r["mtl_um"])
print(rf.tempo.thermochron.ahe(np.array([12.0, 0.0]), np.array([120.0, 0.0]), 60.0, 28.0)["age_ma"])
```

## Limits and common problems

* **Detrital grains.** Sediments carry the history of their source. Reset grains (no provenance age) cannot be older
  than their rock; a sample whose ages are older than its rock is reported, and a provenance age then stands in for
  the source's history — a single constant temperature, not a real detrital mixture. Partly reset samples with grains
  of several sources are better fitted grain by grain.
* **One kinetic population.** Dpar sets the kinetics of the whole sample; a sample with grains of very different
  composition should be split.
* **RDAAM** reproduces the damage trend but our closure for 28 ppm is about 3.5 °C below the published value; for
  well-dated cold histories the Durango option is the more conservative comparison.
* **Lengths** are c-axis projected. Lengths measured without the angle to the c-axis are not comparable.
* **Helium** of a sphere: broken grains, zoning in U and Th and implantation from neighbours are not modelled.
* Each run of the calibration runs the models of every row: a table with many He grains makes the fit slower
  (seconds per run).

## Coverage

COVERAGE TMI2 (thermochronology: apatite fission-track and (U-Th)/He ages and lengths computed from the model's
thermal history and compared with the measured data) — the second of RockFace Tempo's innovations, 2.13.0.
