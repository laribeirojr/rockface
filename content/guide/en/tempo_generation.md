# RockFace Tempo: generation and expulsion

## What it is for

A **source rock** holds organic matter (kerogen) that, once buried and heated, turns into oil and gas. The
**Generation and expulsion** tab follows that conversion in every source rock of a 1D model, from its deposition to
today, and tells you **when** the rock began to give off petroleum, **how much** it made and **how much left it**.
It gives you:

* the **source rocks** of the model with their organic content (**TOC**), their quality (**hydrogen index, HI**) and
  their **kinetics** — how fast the kerogen reacts with temperature;
* a **library of kinetics** with the source of every value, and an **editor** for your own;
* the **transformation ratio** (the share of the kerogen already converted) through time;
* the oil and gas **generated**, **retained** in the source rock, **expelled** from it and, for the oil kept inside,
  **cracked** to gas and coke;
* the **onset of expulsion** (age and temperature), its highest rate and its end, today's TOC and HI;
* the **events chart** of the petroleum system and the plots of generation and of the kinetics.

## Before you start

* A 1D model with its burial and thermal histories (*RockFace Tempo: the burial history*, *RockFace Tempo:
  temperature and maturity*) — the temperatures drive the reactions.
* The layers of the model have their **roles** (source, reservoir, seal, overburden) in the **Basin model** tab; the
  events chart draws them.
* The **ILLUSTRATIVE basin** already has an ILLUSTRATIVE source rock: the shale below the salt with a TOC of 4 % and
  an HI of 500 mg HC/g TOC, on the LLNL type II kinetics. Its richness is invented; the kinetics are published.

## Step by step

1. **Generation and expulsion** tab: choose the **model**; its history is computed at once.
2. **Source rocks**: one row per source rock — the **layer** (by its top horizon), the **TOC** in %, the **HI** in
   mg HC/g TOC (the values at deposition, before any conversion) and the **kinetics**. **+** adds a row, **−** removes
   the selected one.
3. **Expulsion and cracking**: the **oil retained** and the **gas retained** per gram of organic carbon (0.1 and
   0.02 by default), the **carbon in petroleum** (0.85 by default) and whether the retained oil **cracks** into gas
   and coke.
4. **Kinetics library**: choose a model to see its components, its cracking and its source. **Edit…** opens it in the
   editor (a built-in model is saved as a copy under a new name), **New…** starts an empty one, **Delete** removes one
   of your own that no source rock uses, **Import…** and **Export…** read and write a model as JSON.
5. In the **editor**: the **name** and the **source** (the publication); one row per **component** with its name, its
   **phase** (oil or gas), its **fraction of the potential**, its frequency factor **A** (1/s), its **energies**
   (kcal/mol) and their **weights**, separated by commas. **Gaussian (mean, σ)** fills the selected row with a normal
   distribution of energies. Tick **Cracking of the retained oil** to give its gas yield (the rest becomes coke), A,
   energies and weights. **Save** checks and keeps the model.
6. **Save and compute**. The summary gives, for each source rock, the TOC and HI at deposition and today, the
   transformation ratio today, the oil and gas generated, expelled and retained (kg per m² of the layer), the onset of
   expulsion with its age and temperature, the age of the highest rate and the age by which 99 % of today's
   expulsion had happened; warnings follow.
7. Choose the **plots** in the two panes — **generation and expulsion through time**, the **events chart**, the
   **kinetics**, the burial history with maturity windows, the burial history — and **Save the plot…** (PDF, DXF,
   SVG or PNG). **Export the generation (CSV)…** writes each source rock's transformation ratio and masses at every
   time step.

## How it works

* **Kinetics.** The kerogen is a set of **components**, each a set of parallel first-order reactions with the rate
  k = A·exp(−E/RT) for every activation energy E of its distribution (Tissot & Espitalié 1975; Burnham & Sweeney
  1989). The share of a reaction left is exp(−I), with I the rate added up along the temperature history; the
  component's transformation ratio is the weighted sum of the shares converted. Within a time step the temperature
  changes linearly, and the step is cut into sub-steps short enough for the fastest rate to change little.
* **Potential.** The petroleum a cell can make is its rock mass × TOC × HI; each component's fraction of that
  potential becomes oil or gas as it converts. A **two-component** model has one oil and one gas component; a
  **bulk** model one component taken as oil; a **multicomponent** model any number.
* **Cracking.** Oil kept in the source rock cracks by its own first-order reactions; a share (the yield) becomes gas
  and the rest coke, which stays in the rock as carbon.
* **Retention and expulsion.** The source rock holds petroleum up to a capacity proportional to its residual organic
  carbon (Pepper & Corvi 1995, Part III: about 0.1 g of oil and 0.02 g of gas per gram of carbon); what exceeds it is
  expelled at that step. The residual carbon is the initial carbon less the carbon of the petroleum generated (its
  carbon fraction) plus the coke; it shrinks as the rock matures, so the rock holds less.
* **Today's TOC and HI.** The TOC is the residual carbon (with that of the retained petroleum) over the rock mass;
  the HI is the potential not yet converted over that carbon.
* **The events chart** (Magoon & Dow 1994) shows when the layers of each role were deposited, the period of
  expulsion of each source rock and the **critical moment**, taken here as the time of its highest expulsion rate.
* **The built-in kinetics**, with their sources: **Type II (LLNL), oil and gas** — A = 3.012·10¹³ 1/s, 5, 20, 50,
  20 and 5 % of the potential at 49–53 kcal/mol, oil and gas potentials of 350 and 65 mg/g TOC, oil cracking at
  A = 1.015·10¹² 1/s and 54 kcal/mol with half to gas (Lawrence Livermore National Laboratory, Burnham & Sweeney
  1989, as tabulated in AAPG Search and Discovery article 98004, table 3); **Type II-S, Monterey** and **Type II-S,
  Kirkuk** — A = 1.5·10¹⁴ 1/s with discrete distributions from 40 to 60 kcal/mol (Tissot, Pelet & Ungerer 1987, in
  the same table); **Type I, generic** and **Type II, generic** (Burnham, Lawrence Livermore National Laboratory,
  OSTI 10185623); and the **organofacies of Pepper & Corvi** (1995, Part I, Marine and Petroleum Geology 12(3):
  291–319, tables 3, 4 and 6), each with an oil and a gas component as a Gaussian distribution of energies with one
  A, and the share of gas G° typical of the organofacies: **A** (marine, siliceous or carbonate; oil A = 2.13·10¹³
  1/s, mean 206.4 kJ/mol, σ 8.2; gas 0.17), **B** (marine, siliciclastic; 8.14·10¹³, 215.2, 8.3; gas 0.17), **C**
  (lacustrine; 2.44·10¹⁴, 221.4, 3.9; gas 0.13), **D/E** (terrigenous, waxy; 4.97·10¹⁴, 228.2, 7.9; gas 0.23) and
  **F** (terrigenous, wax-poor; 1.23·10¹⁷, 259.1, 6.6; gas 0.44). The authors call the gas kinetics of D/E
  unreliable, so D/E uses the gas kinetics of F, as they advise. Other published sets are entered in the editor with
  their source.

## What was checked

* **Isothermal conversion** equals the closed form 1 − exp(−k·t) to 10⁻⁹.
* **Constant heating** agrees with an adaptive ODE solver (LSODA) within 4·10⁻⁶ in the transformation ratio.
* **Gaussian distributions** keep their mean and standard deviation; one given in kJ/mol is converted.
* **Mass balance**: the oil generated equals the oil retained, expelled and cracked, and the cracked oil equals the
  gas and coke it made, to 10⁻⁹ of the amounts. Without retention everything is expelled; with a very large one
  nothing is.
* **Cracking in a closed system** at constant temperature follows exp(−k·t), with half of the cracked oil as gas.
* **Order of the kinetics** at a geological heating rate of 2 °C/Ma: the sulphur-rich type II-S kerogens convert first
  (half at about 110 °C), the type II near 130 °C and the type I last (about 142 °C), as the literature describes.
* **The organofacies of Pepper & Corvi** against the windows of their table 5 (10 to 90 % converted at 2 °C/Ma):
  oil A 95–135 °C, B 105–145, C 120–140, D/E 120–160, F 145–175; gas A 105–155, B 140–210, C 135–170, D/E and F
  175–220. Every limit is met within 5 °C, except the end of C's gas (178 °C against 170).
* **The ILLUSTRATIVE basin**: its source rock, laid down on a hot rift, begins to expel at 122 Ma near 86 °C, has its
  highest expulsion rate at 120 Ma and is about 40 % converted today, with about 72 % of its oil expelled; its TOC
  falls from 4 to 3.5 % and its HI from 500 to about 340.

## From a script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
gh = m.generation()
s = gh.source("Base Salt")
print(s.tr[-1], s.onset, s.peak, s.toc_now, s.hi_now)
print({k: v[-1] for k, v in s.masses.items()})             # kg/m² today
print(prj.kinetics())                                      # the library with sources
print(prj.kinetics_model("pepper_corvi_b")["components"][0]["A"])   # organofacies B, oil
prj.save_kinetics({"name": "ILLUSTRATIVE gaussian", "source": "ILLUSTRATIVE",
                   "components": [{"phase": "oil", "A": 1e14, "mean": 52.0, "sigma": 2.0}]})
m.set_generation(sources={"Base Salt": {"toc": 4.0, "hi": 500.0, "kinetics": "ILLUSTRATIVE gaussian"}},
                 oil_sorption=0.15)
m.write_plot("events.pdf", kind="events")
m.write_plot("kinetics.svg", kind="kinetics", lang="pt")
m.write_generation_csv("generation.csv")
```

## Limits and common problems

* The history is that of one point (1D); where the expelled petroleum goes — migration and accumulation — comes in
  2.8.0–2.9.0, and 2D and 3D models in 2.6.0 and 2.7.0.
* Expulsion follows a sorption capacity only; the pressure of the generated petroleum and its effect on the pore
  pressure are not modelled.
* The gas generated and expelled is one phase; its composition and the composition of the oil (components such as
  C1, C2–C5, C6+) are not tracked.
* The TOC and HI are those at deposition; values measured on mature samples must first be restored.
* A kinetic model is only as good as its source: a model without cracking leaves the retained oil uncracked, with a
  warning.

## Coverage

COVERAGE PME1 (source rocks: organic content, quality and kinetics), PME2 (a database of reaction kinetics;
two-component kinetics), PME3 (multicomponent kinetics), PME4 (transformation ratio, generation and the onset of
expulsion), PME5 (adsorption in the source rock and expulsion), PME6 (kinetics and component editor) — RockFace Tempo
2.5.0; the organofacies of Pepper & Corvi in 2.14.1.
