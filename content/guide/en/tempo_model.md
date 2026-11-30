# RockFace Tempo: lithologies and the basin model

## What it is for

A **basin model** says what each layer is made of, when it was deposited and what happened to it afterwards. In 2.1.0
you build the **1D model** of a well or a point — the column every later calculation runs on — and the **library of
lithologies** it uses:

* the **Lithologies** tab lists the lithologies with their grain density and the law that turns depth into porosity,
  each value with its source; you add your own lithologies and **mixtures**;
* the **Basin model** tab makes a model at a well or a pseudo-well: one **layer** below each horizon, with its
  lithology, its **role** in the petroleum system (overburden, seal, reservoir, source rock, underburden), its present
  thickness and its **age of deposition**; and the **events** that removed or interrupted the record — **erosions**,
  with the thickness removed, and **hiatuses**.

From 2.2.0 the model gives the burial history; 2.3.0 adds temperature and maturity.

## Before you start

* Horizons with ages and, at the well, tops or depth surfaces for every horizon (*RockFace Tempo: the earth model,
  wells and stratigraphy*; *RockFace Tempo: surfaces, maps and the well section*) — or the **ILLUSTRATIVE basin**,
  which already has a model at ILLUSTRATIVE-T1.

## Step by step

1. **Lithologies** tab: the table shows each lithology's grain density, surface porosity φ0, compaction coefficient
   c, the porosity at 1 and 3 km, whether it compacts, and the source.
2. To add your own: a **name**, the **grain density**, **φ0** and **c**, and the **source of the values**; or a
   **mixture** written as *shale 0.7; sandstone 0.3* (the fractions add up to 1). **Save the lithology**. The library's
   own lithologies cannot be changed: make a copy with another name.
3. **Basin model** tab: **New 1D model…** asks for a name and a well. The layers come from the framework at that
   well — tops first, depth surfaces where a top is missing — each named *top – base*, with the ages of its two
   horizons as the time of deposition.
4. For each layer choose a **lithology** and a **role**, adjust the thickness or the ages if needed (for example, a
   layer whose deposition started later than the age of its base), and press **Save the layers**.
5. Events: choose **erosion** or **hiatus**, the horizon where it happened (the top of the layer below), the start
   and end in Ma and, for an erosion, the thickness removed; **Add the event**. The table of events lists everything
   from the oldest: the deposition of each layer, the deposition of the section later eroded, the erosion, the hiatus.
6. **Check** lists the problems a reviewer would point out: a layer without a lithology or without ages, a layer that
   starts after it ends, two depositions that overlap, an event outside the time between the layers around it, two
   events that overlap.

## How it works

* **Porosity with depth** follows Athy's law, φ = φ0·e^(−c·z), with z the depth below the sediment surface in km. The
  values for shale, sandstone, chalk and shaly sandstone are those of Sclater & Christie (1980); halite and the
  basement do not compact.
* **Mixtures** take the arithmetic mean of their components' parameters, weighted by the fractions.
* **Erosion.** At an unconformity, the eroded section was deposited between the end of the layer below and the start
  of the erosion, and removed during the erosion; the table shows both, so the burial history of 2.2.0 can rebuild it.

## What was checked

* The built-in values against Sclater & Christie (1980): shale φ0 0.63 and c 0.51 /km give 38 % porosity at 1 km and
  14 % at 3 km; sandstone (0.49, 0.27 /km) 37 % and 22 %.
* The model of the ILLUSTRATIVE basin passes every check; a layer left without a lithology, or an erosion placed
  inside the deposition of the layer above, is reported.

## From a script

```python
m = prj.tempo_example()                      # ILLUSTRATIVE
for ly in m.layers():
    print(ly["name"], ly["lithology"], ly["role"], ly["from_ma"], ly["to_ma"], ly["thickness_m"])
m.set_layer("Top Albian", lithology="sandstone", role="reservoir")
m.add_event("hiatus", "Base Tertiary", 70.0, 66.0)
print(m.check())
e = prj.earth()
e.save_lithology("Marl (own)", source="lab measurements", mixture=[("shale", 0.6), ("chalk", 0.4)])
m2 = prj.new_tempo_model("At W-7", well="W-7", lithologies={"Top Salt": "halite"})
print(rf.lithology.porosity(rf.lithology.get(None, "shale"), 2000.0))
```

## Limits and common problems

* A model is 1D in this version; 2D (along a section) comes in 2.6.0 and 3D (from maps) in 2.7.0.
* The library holds the mechanical properties (density and compaction); the thermal properties come in 2.3.0 and the
  permeability in 2.4.0.
* A horizon without depth at the model's well is left out of the column and reported by the framework.

## Coverage

COVERAGE PMA1 (layers with lithology, role and age), PMA2 (erosion and hiatus), PMA4 (the 1D model at a well or a
pseudo-well), PMB1 (the library of lithologies, its editor and mixtures) — RockFace Tempo 2.1.0.
