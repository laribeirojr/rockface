# RockFace Tempo: the burial history

## What it is for

The **burial history** shows how deep each layer of a 1D model has been through time: the sediments decompacted back
to the thickness they had when they were laid down, the sections that erosion later removed, the water above the
sea floor and the subsidence of the basement. It is the base of everything that follows — temperature and maturity
(2.3.0), pressure (2.4.0), generation and expulsion (2.5.0). The **Burial history** tab gives you:

* the model's **paleo water depth** and **sea level** through time, as tables of age and metres;
* the history computed from the present column, with the **fit** of every layer and the **deepest burial** of every
  horizon;
* two **plots side by side**, each chosen on its own: the burial plot, the column today, one horizon through time and
  the subsidence (total, tectonic and water depth) — saved as PDF, DXF, SVG or PNG;
* the depths of the horizons through time as a **CSV** file.

## Before you start

* A 1D model with a lithology and the ages of deposition for every layer, and its erosions and hiatuses
  (*RockFace Tempo: lithologies and the basin model*) — or the **ILLUSTRATIVE basin**, whose model at ILLUSTRATIVE-T1
  already has a paleo water depth from 130 Ma to today.

## Step by step

1. **Burial history** tab: choose the **model**. Its history is computed at once with the settings kept in it.
2. **Paleo water depth**: one row per age in Ma with the depth of water in metres; **+** adds a row and **−** removes
   the selected one. Between two rows the depth is interpolated linearly; before the oldest and after the youngest it
   stays constant. An empty table keeps today's water depth for the whole history.
3. **Sea level**: the height of the sea above today's level at each age (negative when it was lower). An empty table
   keeps it at today's level.
4. **Time step** (Ma) and **cell thickness** (m): the history is computed at every time step and at every age of the
   model (the start and end of each deposition and erosion); each layer is cut into cells of about that thickness.
   The **mantle** and **water densities** are those of the tectonic subsidence.
5. **Save and compute**. The summary under the button says how many layers were fitted to their present thickness and
   how deep each horizon has ever been below the sediment surface, and when; a warning appears if the water depth of
   today does not match the depth of the sea floor at the well.
6. Choose the **plots**: the first pane starts with the burial plot, the second with the column today; the second can
   be left empty. **Below the sediment surface** draws the burial plot in depths below the sea floor instead of
   TVDSS; for a horizon through time, choose the horizon. **Save the plot…** writes PDF, DXF, SVG or PNG.
7. **Export the depths (CSV)…** writes one row per time step: the age, the sea level, the water depth, the sea floor,
   every horizon in TVDSS and the tectonic subsidence.

## How it works

* **Cells of constant solid.** Each layer is cut into cells; a cell keeps its *solid* thickness for ever — grains are
  neither made nor lost. Its thickness at any time is the solid divided by 1 − φ, where φ is the porosity given by
  the lithology's law (Athy 1930, with the coefficients of Sclater & Christie 1980) at the depth of the cell's middle
  below the sediment surface.
* **Deposition and erosion.** A layer is deposited evenly in solid from the start to the end of its age of
  deposition, the bottom cell first; an eroded section is deposited after the layer below it and removed from the top
  down during the erosion.
* **Irreversible compaction.** The porosity follows the deepest burial the cell has had, not its present depth: a
  rock lifted by erosion keeps the porosity it had when it was deepest (Hantschel & Kauerauf 2009, ch. 2 and 3).
* **The solid is found, not given.** What is known is each layer's present thickness and each eroded section's
  thickness when the erosion began. The history is run forward and each layer's solid corrected by the ratio of the
  wanted to the modelled thickness until every layer is reproduced to 1 mm — the classic decompaction of Sclater &
  Christie (1980) and Allen & Allen (2013), done forward so that irreversible compaction and erosion are honoured.
* **Depths.** TVDSS, metres below today's sea level, positive down: the sediment surface lies at the water depth minus
  the sea level of the time.
* **Tectonic subsidence** (Airy isostasy; Steckler & Watts 1978; Allen & Allen 2013, eq. 9.30): the depth the basement
  would have under water alone, Y = S·(ρm − ρb)/(ρm − ρw) + Wd − ΔSL·ρm/(ρm − ρw), with S the decompacted sediment
  thickness, ρb its mean bulk density, Wd the water depth and ΔSL the sea level; ρm 3300 and ρw 1030 kg/m³ by default.

## What was checked

* **Decompaction against the closed-form integral.** A shale layer 1000 m thick between 1000 and 2000 m below the sea
  floor holds the solid given by the integral of 1 − φ0·e^(−c·z) over its depths; laid alone at the surface it must be
  the thickness h0 with the same solid, found independently by root search: about 1300 m. The history gives it within
  0.2 %.
* **Irreversibility.** Under 600 m of a section later eroded, the layer below compacts; once the section is removed it
  keeps its thickness and porosity until it is buried deeper again; today it has exactly the thickness of the well.
* **Conservation.** At every time the solid of the cells present equals the solid deposited and not yet eroded.
* **Airy.** With a rock that does not compact (porosity 30 %, grain density 2650), the tectonic subsidence equals the
  hand formula to the micrometre, and with no sediment it is the water depth corrected for the sea level.
* **The ILLUSTRATIVE basin**: every layer reproduced today to 1 mm; Top Oligocene 300 m below the sediment surface at
  20 Ma, under the section eroded between 20 and 15 Ma, and at the surface at 15 Ma.

## From a script

```python
m = prj.tempo_example()                      # ILLUSTRATIVE
m.set_settings(pwd=[[0, 1800], [23, 1600], [66, 1200], [113, 50]], sea_level=[], dt_ma=0.5)
h = m.burial()
for f in h.fit:
    print(f["layer"], f["wanted_m"], f["model_m"])
print(h.max_burial("Top Salt"))              # (age in Ma, metres below the sediment surface)
print(h.depth_of("Top Albian")[h.at(66.0)])  # TVDSS at 66 Ma
m.write_plot("burial.pdf", kind="burial", below_seafloor=True)
m.write_plot("subsidence.svg", kind="subsidence", lang="pt")
m.write_burial_csv("burial.csv")
```

## Limits and common problems

* The history is that of one point (1D); the burial along a section comes in 2.6.0 and over maps in 2.7.0.
* Compaction depends on depth only (mechanical compaction by the porosity law); compaction driven by effective stress
  and overpressure comes with the pressure in 2.4.0, and chemical compaction later.
* A layer without a lithology or without ages stops the computation and is named in the summary; a bad row in a table
  (a letter, a negative age) is reported, not saved.
* The model's ages are always computed, whatever the time step; a smaller step draws smoother curves between them
  and follows the deepest burial more closely, so it changes the result only a little.

## Coverage

COVERAGE PMA8 (paleo water depth and sea level through time), PMC1 (decompaction and burial history), PMC2 (tectonic
subsidence), PMJ1 (burial, depth and time plots), PMJ2 (the 1D viewer with its inputs and two plots side by side) —
RockFace Tempo 2.2.0.
