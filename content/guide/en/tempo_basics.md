# RockFace Tempo: the earth model, wells and stratigraphy

## What it is for

**RockFace Tempo** models the history of a sedimentary basin: how its layers were buried, heated and pressured, and
when its source rocks generated oil and gas. It works on the **earth model** of the project — one model of the
subsurface that Tempo and the applications after it share:

* the project's **coordinate system** (an EPSG code);
* the **wells** of the project with their position, datum, water depth and total depth, and **pseudo-wells**
  (points of interest without data);
* the **stratigraphic framework**: the horizons with their **age** and kind (conformable, unconformity, basement),
  each placed in the international chronostratigraphic chart;
* the **well tops**, each with its measured depth, its depth below sea level (TVDSS) and its position along the
  well's path.

This version (2.1.0) builds the model. The burial history comes in 2.2.0, temperature and maturity in 2.3.0, pressure
in 2.4.0 and generation in 2.5.0.

## Before you start

* A project (File → New project in Petro, or any `.rockface` file). Open Tempo from Petro (Home → Tempo,
  Ctrl+Shift+B), from the welcome window, or on its own (`rockface tempo project.rockface`).
* To learn, press **ILLUSTRATIVE basin** in Tempo's toolbar: a synthetic basin of known truth, 40 × 40 km, with six
  wells (one deviated), eight horizons from the seafloor to the basement, their tops, interpreted depth maps and a 1D
  model. Every name in it carries the word ILLUSTRATIVE; it is not a real basin.

## Step by step

1. **Stratigraphy** tab: type the **EPSG** code of the project's coordinate system and press **Set**; its name is
   shown beside it. Changing it later does not convert the positions already stored — the program asks first.
2. **New horizon…** adds a horizon. In the table, type its **age** in Ma, choose its **kind** and its colour, and
   press **Save the horizons**. The last column shows the unit of the time scale at that age (for example *Lower
   Cretaceous (Cretaceous)*).
3. **Sort by age** puts the horizons from the youngest to the oldest; **Check** lists what a reviewer would ask: a
   horizon without an age, one younger than the horizon above it, two basements.
4. **Wells and tops** tab: the wells of the project. Type their position (x, y in the project's system), **datum**
   (height of the depth reference above sea level), **water depth** and **total depth**, and press **Save the
   wells**. **New pseudo-well…** asks for a name and a position.
5. Pick a well: its tops are listed with MD, TVDSS, x and y. Choose a horizon, type the **MD** and press **Add or
   change**; **Delete the top** removes the selected one.
6. **Import tops (CSV)…** reads a table with the columns *well*, *horizon* and *MD* (headers in English, Portuguese
   or Spanish); wells not in the register can be created. **Export tops (CSV)…** writes them all.

## How it works

* **Depths.** Measured depths (MD) are along the well from its datum. TVDSS (true vertical depth below sea level,
  positive down) is the depth along the well's survey (minimum curvature, as in the well trajectory) minus the datum's
  height. A vertical well without a survey has TVDSS = MD − datum.
* **Time scale.** The ages come from the *International Chronostratigraphic Chart* of the International Commission on
  Stratigraphy (v2024/12): eons, eras, periods and the epochs of the Cenozoic, with their names in the three
  languages. A project may keep its own table of units (from a script). The colours of the units are approximations
  for the screen, not the chart's official codes.
* **Units.** Inside, everything is SI (metres, seconds, kelvin, pascals); ages in Ma, times in milliseconds two-way.

## What was checked

* The ages of the chart (the bases of the periods and of the Cenozoic epochs) against the published chart v2024/12.
* On the ILLUSTRATIVE basin, the TVDSS of every top of the deviated well against the analytic depth of the horizon
  at the top's position (within the ±2 m noise added on purpose).
* Tops written to CSV and read back come out the same.

## From a script

```python
import rockface.api as rf

prj = rf.open("basin.rockface")
e = prj.earth()
e.set_crs(32725)
e.set_well("W-1", x=420000, y=7620000, datum_m=25, water_depth_m=1800)
e.set_horizon("Top Salt", age_ma=113.0)
e.set_top("W-1", "Top Salt", 4100.0)
print(e.tops("W-1"), e.check_framework())
print(rf.timescale.label(113.0, "en"))
```

## Limits and common problems

* A top needs the well's position to have x and y; a well without a position still keeps its tops by depth.
* A deviated well needs its survey (Petro → Wells) for the TVDSS and the position of its tops.
* The time scale goes down to the epochs of the Cenozoic, the series of the Cretaceous and the Permian and the
  subperiods of the Carboniferous; stages are not listed.

## Coverage

COVERAGE PMA1 (layers as dated events of the framework), PMA3 (wells, pseudo-wells and tops) — RockFace Tempo 2.1.0.
