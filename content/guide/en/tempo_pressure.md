# RockFace Tempo: pressure and compaction

## What it is for

The **pressure history** follows the pore pressure of every layer of a 1D model from its deposition to today. When
mud is buried faster than its water can leave, the water carries part of the weight of the rocks above, the pressure
rises above hydrostatic (**overpressure**) and the rock stays more porous than it would otherwise be
(**undercompaction**). This is **compaction disequilibrium**, the commonest cause of overpressure in young basins.
The **Pressure** tab gives you:

* **compaction under effective stress**: the porosity follows the largest effective stress the rock has borne, not
  its depth;
* the **overpressure** through time, with the water flowing through the **permeability** of each lithology;
* **quartz cementation** of sandstones with temperature, which lowers their porosity and permeability;
* a **fracture limit** above which the rock is taken to fracture and release water;
* the **measured pressures and porosities**, the misfit, the **calibration of the permeability** and the **pore
  pressure predicted from porosity**;
* the plots: the burial history with **lines of equal overpressure**, today's pressures and effective stress
  against depth, today's porosity and permeability, and a horizon's pressure through time.

## Before you start

* A 1D model with its burial history and thermal history (*RockFace Tempo: the burial history*, *RockFace Tempo:
  temperature and maturity*) — the temperatures drive the water viscosity and the cementation. The **ILLUSTRATIVE
  basin** already has ILLUSTRATIVE pressure tests and log porosities at ILLUSTRATIVE-T1.
* The **Lithologies** tab shows each lithology's **permeability law**, its permeability at a porosity of 0.2 (in
  millidarcy) and its fraction of detrital quartz. Your own lithologies take a law and its values; a lithology
  without them is treated as a mudstone with 50 % clay, with a warning.

## Step by step

1. **Pressure** tab: choose the **model**; its pressure history is computed at once.
2. **Compaction and overpressure**: tick **Quartz cementation** to let sandstones cement above the **start
   temperature** (80 °C by default); set the **fracture limit** as a fraction (0.9 by default) — the pore pressure
   stays below the hydrostatic pressure plus that fraction of the difference between lithostatic and hydrostatic.
3. **Permeability factors**: one row per lithology (or **all lithologies**) with a factor that multiplies its
   permeability; 1 leaves it as it is.
4. **Measured pressures and porosities**: one row per measurement — the **kind** (pore pressure in MPa or porosity
   as a fraction), the **TVDSS** in metres, the **value** and its **uncertainty** (empty: 1 MPa or 0.03). **Import
   CSV…** reads a file with the columns kind, depth_m, value and optionally sigma and note. These rows live in the
   same table as the temperatures and reflectances of the thermal tab; each tab shows and saves its own kinds.
5. **Save and compute**. The summary gives the pressures at the base today, the pressure, overpressure and porosity
   at every horizon, and for each kind of measurement the number of points, the mean difference (model minus
   measured) and its root mean square; a warning says when the fracture limit was reached.
6. **Calibrate the permeability** of one lithology or of all: the factor that makes the misfit least is found
   (between 0.001 and 1000) and saved; the summary shows it before and after.
7. **Pressure from the measured porosities** turns every measured porosity into a pore pressure by the
   equivalent-depth relation of its lithology, and compares it with the model.
8. Choose the **plots** in the two panes and **Save the plot…** (PDF, DXF, SVG or PNG). **Export the pressures
   (CSV)…** writes every horizon's pore pressure, overpressure and lithostatic pressure at every time step.

## How it works

* **Stresses.** The hydrostatic pressure is that of a water column from the sea surface of the time; the
  lithostatic pressure adds the weight of the grains above less their buoyancy, which does not depend on the
  porosity; the effective stress is the lithostatic pressure less the pore pressure (Terzaghi). Pressures are gauge
  pressures in MPa.
* **The normal-compaction trend.** A lithology's porosity–depth law (Athy; Sclater & Christie 1980) is turned into
  a porosity–effective-stress law: under hydrostatic pressure, a column of the lithology has at each depth a known
  effective stress, and a rock with that effective stress gets that porosity — the **equivalent-depth** relation
  (Magara 1978). With hydrostatic pressure the column compacts exactly as in the burial history; with overpressure
  it is less compacted. Unloading does not swell the rock.
* **The overpressure.** In each cell the water lost by compaction must flow out through the cells above (Darcy's
  law; Gibson 1958; Bethke & Corbet 1988). The equation is solved implicitly at every time step with the overpressure
  zero at the sea floor and no flow through the base; the compressibility of the rock comes from the trend, the
  compressibility of water is 4.5·10⁻¹⁰ 1/Pa (Fine & Millero 1973), the water viscosity changes with the
  temperature of the thermal history. The solid thicknesses are fitted again so that today's thicknesses are
  honoured with this compaction.
* **Permeability laws**, each with its source: **Kozeny–Carman** (Carman 1937), k = 0.2·φ³/((1 − φ)²·Sg²) with Sg
  the grains' surface per volume — from the grain size (sandstone: 0.25 mm, Wentworth 1922) or the specific surface
  (chalk: 2 m²/g, Røgen & Fabricius 2002); **mudstones** by Yang & Aplin (2010), from the void ratio and the clay
  fraction (shale: 0.6); **constant** (halite 10⁻²² m², Beauheim & Roberts 2002; basement 10⁻²⁰ m², a round value);
  **mixtures** by the geometric mean of their components at the same porosity (Warren & Price 1961), as the shaly
  sandstone (half sandstone, half shale).
* **Quartz cementation** (Walderhaug 1996): above the start temperature quartz precipitates on the detrital quartz
  grains at a rate that grows tenfold every 45 °C, on a surface that shrinks as the pores fill; the porosity is the
  mechanical porosity less the cement, and the permeability follows it. The built-in sandstone has 65 % quartz
  grains, the shaly sandstone half of it.
* **Pressure from porosity.** A measured porosity gives, through the trend of its lithology, the effective stress
  the rock has borne; the pore pressure is the model's lithostatic pressure less that stress. Where the rock is
  unloading or cemented this gives too little pressure; salt and other rocks without a trend give none.

## What was checked

* **Consolidation** of a loaded layer drained at the top and closed at the base against Terzaghi's series solution:
  within 1 % of the load; a load without flow is carried entirely by the water.
* **The hydrostatic limit**: a permeable sandstone laid down slowly keeps hydrostatic pressure, and every cell has
  the porosity of the burial history at its depth (within 0.003).
* **The undrained limit**: an impermeable mud laid down fast carries more than 95 % of the load in its water and
  keeps a porosity above 0.55; with a fracture limit of 0.8 the overpressure stops at 0.8 of the load.
* **Quartz cementation**: the stepwise integration equals Walderhaug's closed form for steady heating.
* **Water viscosity** within 1.5 % of the reference values at 20 and 100 °C; **Kozeny–Carman** and **Yang & Aplin**
  equal their formulas.
* **The ILLUSTRATIVE basin**: the sands and the chalk stay near hydrostatic; the shale below the salt, sealed by
  it, reaches about 30 MPa of overpressure and keeps porosities near 0.3–0.5. Its measurements were drawn from the
  model with the default permeabilities and errors of 0.5 MPa and 0.02. With every permeability put off tenfold
  (factor 0.1), the calibration brings the factor back to about 1.4 and the misfit falls about eightfold.
* **What the data cannot tell**: in the ILLUSTRATIVE basin the overpressure below the salt is controlled by the
  salt seal, so the shale's permeability alone is poorly resolved — calibrating the shale alone leaves its factor
  almost anywhere between 1 and 10 at the same misfit. A flat misfit says the data do not constrain that factor.

## From a script

```python
m = prj.tempo_example()                       # ILLUSTRATIVE
ph = m.pressure()
print(ph.horizon("Base Salt")["u"][-1])       # overpressure today, MPa
print(ph.misfit()["by_kind"])                 # n, bias and RMS of pressures and porosities
m.set_pressure(perm_factor={"*": 0.1})
print(m.calibrate_permeability("*"))          # the factor before and after, the misfits
print(m.predict_pressure([(5500.0, 0.35)]))   # pore pressure from a porosity
print(prj.earth().permeability("sandstone", [0.1, 0.2]))      # m²
m.write_plot("pressure.pdf", kind="pressure")
m.write_plot("overpressure.svg", kind="burial_pressure", lang="es")
m.write_pressure_csv("pressure.csv")
```

## Limits and common problems

* The history is that of one point (1D): water flows only vertically; lateral drainage along a dipping sand comes
  with the 2D model (2.6.0).
* Only compaction disequilibrium is modelled; overpressure from the expansion of water with heat, from the
  generation of hydrocarbons (2.5.0) or from the transformation of clay minerals is not.
* Unloading is rigid: the rock neither swells nor releases stored water.
* The temperatures come from the thermal history computed with the hydrostatic burial history; the small change of
  geometry from overpressure does not feed back into them.
* The fracture limit is a simple fraction of the effective overburden, not a stress model.
* A calibration point below the deepest cell or above the sea floor is left out and counted in a warning.

## Coverage

COVERAGE PMB3 (permeability and compaction under effective stress), PMB6 (porosity reduced by quartz cementation),
PMC7 (pore pressure by compaction disequilibrium and its history), PMD5 (pressure and porosity calibration; pore
pressure prediction) — RockFace Tempo 2.4.0.
