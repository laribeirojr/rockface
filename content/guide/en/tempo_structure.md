# RockFace Tempo: salt, thrusts, restored sections, igneous intrusions and grid refinement

## What it is for

Some basins are not a pile of layers that only sink: salt flows into walls and leaves welds, thrust sheets bury a
column in a moment, sills bake the rocks around them, and some features need finer cells than the rest. The
**Special modules** tab adds to a model:

* **Salt through time** — the thickness of a salt layer at past ages, from a table or restored to the uniform layer it
  was deposited as; the burial, temperature and pressure follow it.
* **Thrust sheets** — a sheet of rock emplaced on the column at once and eroded later, with the saw-tooth geotherm it
  brings.
* **Restored sections** — a section at any age, a horizon flattened on a datum, with the line length and the
  shortening of every horizon.
* **Igneous intrusions** — sills at an age in a layer, their heat and the **contact aureole** of maturity they leave.
* **Local grid refinement** — finer cells in the layers that need them, and a **refined window** of a 3D model.

## Before you start

* A **1D model**, a **section** or a **3D model** (*RockFace Tempo: lithologies and the basin model*, *the 2D model
  on a section*, *the 3D model from maps*); **ILLUSTRATIVE basin** in the toolbar writes invented ones, with a halite
  layer, Top Salt.
* The salt layer's lithology must not compact (halite, or a salt of the project).
* For a restoration, a section (2D model).

## Step by step

1. **Special modules** tab, **Model**: the model to change.
2. **Salt**: the salt layer and how its thickness changes — **table of thicknesses** (rows of age and thickness; the
   present thickness closes the table) or **restored to a uniform layer** (a section or a 3D model: the age the
   movement starts and the age it ends). **Apply and compute the temperatures** writes it in the model and shows the
   new history; **Remove the salt movement** takes it away.
3. **Thrusts and restoration**: the horizon at the top of the column when the sheet arrives, the age, the thickness
   and lithology of the sheet, when its erosion starts and when it is gone; **Add the thrust sheet and compute**. For
   a section: the age and the datum (*the sediment surface of that age* or a horizon), then **Restore the section**:
   the pane draws it flattened and the summary lists every horizon's line length and shortening.
4. **Intrusions** (1D model): **+** adds a sill — its layer, age (Ma), thickness (m) and magma temperature (°C);
   **Compute the contact aureoles** draws, against the distance from the sill, today's reflectance with and without
   the sill and the peak temperature, and gives each aureole's extent above and below.
5. **Refinement**: **+** adds a layer and its cell size (m); **Apply the vertical refinement**. For a 3D model the
   window's rectangle and its factor (2 to 10), then **Make the refined window**: a 3D model of its own appears in the
   list, its columns that many times closer.

## How it works

* **Salt.** A salt event gives the layer's thickness at ages; the burial history scales the salt's cells by the
  thickness of the time over today's (the salt does not compact, so its solid thickness is its thickness). In a
  section or a 3D model a table is the mean thickness, scaled at each column by its present thickness; a
  **restoration** gives every column the mean of today's thicknesses before the movement and changes it linearly to
  today's afterwards — the columns stand for equal areas, so the volume of salt is the same at every age (the first
  step of paleo-salt maps, Hudec & Jackson 2007). A column without salt today keeps a weld of 1 m. Salt conducts
  heat about three times better than shale: a thicker salt cools what lies under it (Mello et al. 1995).
* **Thrust sheets.** The sheet is an eroded section that arrives within 10 thousand years: the burial history puts it
  on top of the column, it compacts under its own weight, and it is eroded from the given age. The rocks below are
  buried at once but warm only as heat diffuses, in a time of the order of H²/κ: the saw-tooth geotherm of
  overthrust terrains (Oxburgh & Turcotte 1974; Deming & Chapman 1989).
* **Restoration.** The section history has the decompacted geometry of every column at every time step. A horizon of
  that age is flattened onto a datum by **vertical simple shear**: each column moved by the datum's depth there, which
  keeps vertical thicknesses (Gibbs 1983). **Line-length balancing** (Dahlstrom 1969): in flexural-slip folding a bed
  keeps its length, so the shortening of a horizon is (L0 − W)/L0, L0 its length along the section and W its width.
* **Intrusions.** A sill of thickness h at Tm (1100 °C) with its latent heat (320 kJ/kg over 1100 J/kg/K, added as a
  higher temperature) cools by conduction in rocks of diffusivity 10⁻⁶ m²/s: the temperature rises above the
  background by (T0 − Tb)/2·[erf((h/2 − x)/(2√(κτ))) + erf((h/2 + x)/(2√(κτ)))] at a distance x from its middle and a
  time τ after the intrusion (Jaeger 1964). The background is the model's thermal history at the sill's depth plus x,
  so burial and heat flow go on as before. EASY%Ro is integrated with the pulse on a time axis refined from a year to
  a hundred thermal times after the intrusion, at points 2 % of the sill's thickness apart, up to four thicknesses on
  each side. The aureole is where today's reflectance exceeds the background's by more than 0.1 %Ro.
* **Vertical refinement.** A layer of the refinement table is cut into cells of its own size (at most 200 per layer),
  in 1D, section and 3D models alike; the solids are fitted to the present thicknesses as always.
* **Refined window.** A copy of the parent 3D model — its layers, events, facies, maps and settings — over a rectangle
  inside it, with the depths read again from the surfaces at the finer spacing, linked to its parent. Its sides are
  closed like every model's, so make it wider than the feature it resolves; ``compare`` puts the window's values
  beside the parent's at the parent's columns inside it.

## What was checked

* **Salt in 1D**: rows of three and two times today's thickness are reproduced at their ages and interpolated in
  between; in the salt the temperature gradient is that of the chalk above it times the ratio of their conductivities
  (within 15 %, the salt's more than twice the chalk's). A shale layer is refused (it compacts), and a restoration of
  a 1D model too.
* **Salt restoration** of the ILLUSTRATIVE section from 100 to 20 Ma: the salt's volume is the same at 100 Ma, at
  60 Ma and today (within 0.1 %), uniform over the columns before the movement and equal to today's mean.
* **Thrust sheet**: 3000 m of shale emplaced at 22 Ma on the ILLUSTRATIVE column bury the Base Tertiary horizon by
  more than 2400 m at once while it warms by less than 10 °C (28.8 to 32.9 °C); 2 Ma later it is more than 50 °C
  hotter (133 °C).
* **Line length**: a sine fold of 500 m amplitude and 10 km wavelength over 20 km has the length of its elliptic
  integral (10⁻⁵) and the shortening that follows; the ILLUSTRATIVE section restored at 50 Ma on Top Albian lies flat
  at the datum and keeps every vertical thickness.
* **Intrusions**: at the contact the temperature jumps to (T0 + Tb)/2 and in the middle stays at T0; a million years
  later the pulse is gone. A 30 m sill at 40 Ma in the ILLUSTRATIVE Top Oligocene (host at 13 °C, contact at 702 °C)
  leaves an aureole of 58 m above and 60 m below (1.97 times its thickness); 20 and 40 m sills leave aureoles in the
  ratio 2.2 — the aureole scales with the sill — and every aureole lies within the 30–200 % of the thickness on each
  side found by Galushkin (1997).
* **Refinement**: 10 m cells in the ILLUSTRATIVE source rock (more than four times as many cells) with its present
  thickness kept to 1 cm; a window twice as fine over a quarter of the ILLUSTRATIVE 3D model gives, run column by
  column, the same temperatures at the parent's columns.

## From a script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
m.set_salt("Top Salt", rows=[[113.0, 1900.0], [50.0, 1300.0]])
print(m.thermal().horizon("Base Salt"))
m.remove_salt("Top Salt")
m.set_intrusions([{"layer": "Top Oligocene", "age_ma": 40.0, "thickness_m": 30.0}])
a = m.aureoles().aureoles[0]
print(a.contact_t, a.above_m, a.below_m, a.ratio)
m.set_refinement({"Base Salt": 10.0})
s = prj.tempo_section_example()
s.set_salt("Top Salt", mode="restore", from_ma=100.0, to_ma=20.0)
r = s.restore(age=50.0, datum="Top Albian")
print([(x["horizon"], x["shortening"]) for x in r.lengths])
b = prj.tempo_model3d_example()
w = b.refined_window([400000, 7600000, 420000, 7620000], factor=2)
```

## Limits and common problems

* Salt moves as given (a table or a restoration); its flow is not computed, and the overburden's geometry comes from
  the surfaces of today.
* A thrust sheet is a column's event: the sheet's own history before it arrived and the fault's geometry are not
  modelled; the sheet arrives with the compaction of its own weight.
* The restoration is vertical shear on the decompacted section: no flexural slip of the horizons, no restoration of
  faults' heaves.
* The intrusion is conductive, instantaneous and in rocks of uniform diffusivity; fluids, the heat of reactions and
  of boiling pore water, and many sills interacting are not modelled. The aureole is shown on its own, not added to
  the model's maturity.
* A refined window is a separate model with closed sides; it does not send its results back to the parent.

## Coverage

COVERAGE PMH1 (salt: paleo-salt maps, salt movement), PMH2 (igneous intrusions), PMH3 (paleo-sections and structural
reconstructions, thrust belts) and PMC9 (local grid refinement) — RockFace Tempo 2.10.0.
