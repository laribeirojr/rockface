# RockFace Tempo: facies from logs and from seismic

## What it is for

A layer of a basin model has one lithology until you tell it otherwise. Two kinds of data tell it better: the
**gamma-ray log** of a well, which tells clay from clean rock foot by foot, and a **seismic impedance map**, which
shows where a layer changes laterally. The **Special modules** tab, **Facies**, turns them into lithologies:

* **Lithofacies from a log** (1D model): the shale volume of every sample, its class (sandstone, shaly sandstone,
  shale), and for every clastic layer a lithology of its own — a **shale lithology** with its own clay fraction, or a
  sandstone–shale mixture in the proportions of its shale volume — saved in the project and given to the layers.
* **Facies from seismic** (section or 3D model): at every column the candidate lithology whose impedance at that
  depth is nearest to the map's, written as the layer's facies regions (section) or as a facies map with its legend
  (3D model).

## Before you start

* For logs: a **1D model at the well** and the gamma-ray log as a CSV of two columns, TVDSS (m) and GR (API), one
  sample per line (a header line is skipped).
* For seismic: a **section** or a **3D model**, and an **impedance map** of the layer in the project (a grid from a
  seismic inversion, imported in *RockFace Tempo: the earth model, wells and stratigraphy*); if it is not in kg/m²/s,
  the factor that converts it.

## Step by step

1. **Special modules** tab, **Model**, then **Facies**.
2. **Open a gamma-ray log…**, the **shale volume** method (*linear*, *Larionov, Tertiary rocks*, *Larionov, older
   rocks*, *Clavier*), the **clean** and **shale** lines (0: the 5th and 95th percentiles of the log), and whether to
   **give the lithologies to the model**. **Lithofacies from the log** draws the shale volume coloured by class beside
   the layers and lists each layer's mean shale volume and lithology.
3. For seismic: the **layer**, the **impedance map**, its **factor**, and tick the **candidate lithologies**
   (sandstone and shale by default); **Facies from the impedance map** lists how many columns went to each; with
   *give the lithologies to the model* ticked they become the layer's facies.

## How it works

* **Shale volume.** The gamma-ray index I = (GR − GRclean)/(GRshale − GRclean); Vsh = I (*linear*),
  0.083·(2^(3.7·I) − 1) for Tertiary rocks and 0.33·(2^(2·I) − 1) for older rocks (Larionov 1969, as given by Asquith
  & Krygowski 2004), or 1.7 − √(3.38 − (I + 0.7)²) (Clavier, Hoyle & Meunier 1971).
* **Classes**: sandstone below a shale volume of 0.35, shaly sandstone to 0.65, shale above (RockFace's cutoffs).
* **Lithologies of the layers.** Only clastic layers change — the gamma ray tells clay from clean rock, not a
  sandstone from a carbonate or a salt, so chalk and halite keep theirs. A layer whose mean shale volume is above 0.65
  becomes a **shale lithology**: the library's shale with a clay fraction equal to its Vsh — the clay fraction that
  sets the permeability of mudstones (Yang & Aplin 2010) and the shale gouge of faults; the others become a mixture of
  sandstone and shale in the proportions of Vsh. Taking a volume of shale for a mass fraction of clay is an
  assumption to check with core.
* **Facies from seismic.** For each candidate lithology the program computes the acoustic impedance it would have at
  each column: its porosity at the layer's depth below the sea floor (its compaction law), then the rock physics of
  the geomechanics (Nur's critical porosity and Gassmann's water-filled rock). The candidate nearest to the map's
  impedance, in the logarithm, gives the column's lithology — the rock-physics classification of seismic facies
  (Avseth, Mukerji & Mavko 2005). Along a section, runs of one lithology become regions split half-way between
  columns; in a 3D model the codes become a grid of the project and its legend.

## What was checked

* **Shale volume**: at an index of 0.5 the linear law gives 0.5, Larionov's 0.216 (Tertiary) and 0.33 (older), and
  Clavier's 0.307 — their published formulas.
* **Lithofacies from a log** of the ILLUSTRATIVE well (shale 125 API, shaly sandstone 75, sandstone 25, chalk 15,
  halite 10): the source rock becomes a shale lithology with its clay fraction equal to its shale volume, the
  reservoir sandstone keeps a shale volume below 0.1, the middle shaly sandstone becomes a mixture, the chalk and the
  halite keep their lithologies.
* **Facies from seismic**: an impedance map made from a known split of the ILLUSTRATIVE section's Top Miocene layer,
  about 750 m below the sea floor (sandstone in the west, shale in the east, 2 % noise), is recovered at 95 % of the
  columns or more, and the regions written into the section give shale at its east end; one candidate is refused.
  At the Base Tertiary, about 1.9 km down, sandstone and shale have nearly the same impedance in this rock physics
  (within 2 %, the crossover of sands and shales with depth): there the impedance cannot tell them apart.

## From a script

```python
import numpy as np
m = prj.tempo_example()                                    # ILLUSTRATIVE
z = np.arange(1800.0, 6000.0, 1.0)
gr = 70.0 + 50.0 * np.sin(z / 40.0)                          # an ILLUSTRATIVE log
r = m.lithofacies_from_log(z, gr, method="larionov_tertiary", apply=False)
for row in r["layers"]:
    print(row["layer"], row["vsh"], row["lithology"])
print(prj.vshale([30, 75, 120], 20, 130, "clavier"))
s = prj.tempo_section_example()
out = s.seismic_facies("Top Miocene", "my impedance map", ["sandstone", "shale"])   # a map of yours
print(out["counts"])
```

## Limits and common problems

* The gamma ray sees potassium, thorium and uranium, not clay itself: radioactive sandstones (feldspar, mica, heavy
  minerals) and uranium-rich source rocks look shalier than they are.
* The log must be in TVDSS at the model's place; a deviated well needs its depths converted first.
* The seismic classification is only as good as the inversion and the rock physics: fluids other than water, cement
  and pressure are not in the candidates' impedances. Pick candidates that really differ in impedance.
* One lithology per column and layer: thin beds below the seismic resolution are not seen.

## Coverage

COVERAGE PMH7 (facies refined from seismic) and PMH8 (lithofacies from petrophysical data; shale lithologies) —
RockFace Tempo 2.10.0.
