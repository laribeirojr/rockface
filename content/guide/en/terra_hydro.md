# RockFace Terra: the hydrogeology calculators

## What it is for

The field and office calculations of a hydrogeological or environmental investigation, in the tab **Calculators →
Hydrogeology**: the **materials** of a well, the **purge** before sampling, the **hydraulic gradient** and flow from
two or three wells, the **Lefranc** and **slug** tests, the **pumping test** (Cooper–Jacob and Theis), the **yield**
of a well, the **step-drawdown** test, the **interference** between wells, the distance between **graves and the
water table**, the **double-ring infiltration**, **geometric levelling** and the **percolation** test.

## Before you start

Nothing: the calculators take the numbers you type. Lists (times, drawdowns, levels) are numbers separated by spaces;
wells and stations are groups separated by spaces with their values joined by "/" (for example `0/0/10 100/0/9`).

## Step by step

1. Open **Calculators** and the sub-tab **Hydrogeology**.
2. Fill the box of the calculation; **Compute** writes the answer under it. A missing or impossible value gives "?"
   or the reason.

## Options

| Calculator | Fields |
|---|---|
| Well materials | Bore Ø and casing outer Ø (mm); lengths of pre-filter, bentonite and grout (m) |
| Purge volume | Casing inner Ø (mm), well depth and water depth (m), pump flow (L/min), number of well volumes |
| Hydraulic gradient and flow | Wells x/y/head; k (m/s) and effective porosity for the Darcy flux and the seepage velocity |
| Lefranc test | Test length and hole Ø (m); Q and H for a constant head, or times, heads and the standpipe Ø for a falling head |
| Slug test | Times (s), displacements (m), casing radius, screen length and bore radius (m) |
| Pumping test | Times (s), drawdowns (m), Q (m³/h), distance r to the pumped well (m) |
| Well yield | A drum (volume, time), a free orifice (Ø, head) or the jet of a full horizontal pipe (Ø, x, y) |
| Step-drawdown test | The flows and the drawdowns of the steps |
| Interference | Pumped wells x/y/Q (m³/h), the point, T, S and the pumping time (h) |
| Cemetery | Ground elevation, depth of the grave bottom, highest water depth (m), k of the soil (cm/s) |
| Double ring | Times (min) and levels of the inner ring (cm) |
| Geometric levelling | Bench-mark elevation, back/fore sights per station, the known elevation of the last point and the length (km) |
| Percolation | Times (min) and drops (cm) |

## How it works

* **Materials**: the annular volume π/4·(D² − d²)·L plus 10 % waste; densities 1.6 (pre-filter sand), 1.1
  (bentonite pellets) and 1.8 t/m³ (grout); bags of 25 kg.
* **Purge**: one well volume π·r²·h of the water column; three volumes by default (purging by well volumes;
  follow the sampling plan of the work).
* **Gradient**: with three wells the plane through the heads, i = |∇h| and the azimuth of −∇h; with two wells the head
  difference over the distance. Darcy flux q = k·i; seepage velocity v = q/nₑ.
* **Lefranc** (Hvorslev 1951): k = Q/(F·H) at constant head; k = A·ln(H₁/H₂)/(F·Δt) at falling head, with the
  shape factor F = 2πL/ln(L/D + √(1 + (L/D)²)).
* **Slug** (Hvorslev 1951): T₀ from the straight line of ln(h/h₀) against t; K = rc²·ln(Le/R)/(2·Le·T₀).
* **Pumping test**: Cooper & Jacob (1946) on the second half of the readings, T = 2.30Q/(4π·Δs), S = 2.25·T·t₀/r², with
  u of the first reading used (valid for u < 0.05); Theis (1935) fitted to all the readings by least squares, W(u) =
  E₁(u).
* **Yield**: a drum, Q = V/t; an orifice, Q = Cd·A·√(2gh), Cd = 0.61; a jet, Q = A·x·√(g/2y).
* **Step test** (Jacob 1947): s/Q = B + C·Q; well loss C·Q² and efficiency B·Q/s of each step.
* **Interference**: Cooper–Jacob drawdowns of each well within its radius of influence R = 1.5·√(T·t/S), added.
* **Cemetery**: CONAMA Resolution 335/2003, as amended by 368/2006 — the bottom of the graves at least 1.5 m above the
  highest water table, 10 m where the soil is more permeable than 10⁻⁵ cm/s.
* **Double ring**: the rate of the inner ring in each interval; the final rate is the mean of the last three.
* **Levelling**: elevations by back and fore sights; the closure error against the known elevation, the tolerance
  12 mm·√k (k in km) and the error spread in proportion to the stations.
* **Percolation**: the time per centimetre of the last readings and the infiltration coefficient Ci = 490/(t + 2.5)
  L/m²·day, a fit of the norm's curve used in the literature — **check it against the curve of NBR 17076** before
  using it in a design.

## From a script

```python
rf.hydro.well_materials(150, 60, 5.0, 0.5, 0.3)
rf.hydro.purge(50, 6.0, 2.0, flow_l_min=2)
rf.hydro.gradient([(0, 0, 10.0), (100, 0, 9.0), (0, 100, 10.0)], k_m_s=1e-5, porosity=0.25)
rf.hydro.theis_fit(times_s, drawdowns_m, q_m3_s=0.0056, r_m=30)
rf.hydro.step_test([5, 10, 15, 20], [1.1, 2.4, 3.9, 5.6])
rf.hydro.grave_check(100, 2.0, 4.0, k_cm_s=1e-4)
rf.hydro.levelling(100.0, [("P1", 1.5, 1.2), ("P2", 1.4, 1.6)], closes_on_m=99.999, length_km=0.4)
```

## Limits and common problems

* Cooper–Jacob holds only at late time: check that u < 0.05 in the answer; otherwise use the Theis result.
* The analyses assume a confined, homogeneous and infinite aquifer (Theis, Cooper–Jacob) or a uniform soil around the
  cavity (Lefranc, Hvorslev); leaky, unconfined or bounded aquifers need their own methods.
* The percolation coefficient is marked A CONFERIR: the fit is not the norm's text.

## Coverage

COVERAGE EF2 (well materials), EF7 (purge), EF8 (gradient and flow), EF10 (Lefranc and slug), EF11 (pumping test),
EF12 (yield), EF13 (step test), EF14 (interference), EF15 (cemeteries, CONAMA 335/2003), EF17 (double ring), EF18
(levelling), EF19 (percolation) — RockFace Terra 1.8.0.
