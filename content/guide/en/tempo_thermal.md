# RockFace Tempo: temperature and maturity

## What it is for

The **thermal history** follows the temperature of every layer of a 1D model from its deposition to today, and with
it the **maturity** of its organic matter, measured by vitrinite reflectance (%Ro). It answers when a source rock
entered the oil window and where it is today, and it is checked against the temperatures and reflectances measured
in the well. The **Temperature and maturity** tab gives you:

* the **heat flow** at the base of the sediments through time — from a table, from a **map** of the project read at
  the model's location, or from the **crustal model of a rift** — and a factor that scales it;
* the **sediment–water interface temperature** through time;
* the transient **conduction** of heat through the compacting column of the burial history, with the **thermal
  values of the lithologies**;
* the **vitrinite reflectance** by EASY%Ro, Basin%Ro, Easy%RoV, the reflectance of **solid bitumen** by Easy%RoB, or
  a parallel-reaction model of your own;
* the **calibration data** (measured temperatures and reflectances) — typed, read from a CSV, or taken from the
  **public well temperatures of Australia (OZTemp)** — the misfit and the **calibration of the heat flow**;
* the plots: the burial history with **isotherms** or with the **maturity windows**, today's temperature and
  reflectance against depth with the measurements, the heat flow through time, a horizon's temperature and maturity
  through time, and the subsidence with the rift model.

## Before you start

* A 1D model with its burial history (*RockFace Tempo: the burial history*) — or the **ILLUSTRATIVE basin**, whose
  model already has a rift at 130 Ma, the interface temperature through time and ILLUSTRATIVE measurements at
  ILLUSTRATIVE-T1.
* The **Lithologies** tab shows the thermal values of every lithology: the conductivity of the solid at 20 °C, its
  specific heat and its radiogenic heat. Your own lithologies take your measured values; a lithology without them
  gets typical values and a warning.

## Step by step

1. **Temperature and maturity** tab: choose the **model**; its thermal history is computed at once.
2. **Heat flow at the base of the sediments**, **From**:
   * **a table** — one row per age (Ma) with the heat flow in mW/m²; one row is a constant, several a trend;
   * **the crustal model of a rift** — the **stretching factor β**, the **age of the rift** and the **radiogenic
     heat flow of the crust**; **Fit β to the subsidence** finds the β whose subsidence best matches the tectonic
     subsidence of the burial history after the rift;
   * **a map of the project** — a heat-flow grid (mW/m²), read at the model's location.

   The **factor** multiplies whichever heat flow you chose (1 leaves it as it is).
3. **Sediment–water interface temperature**: one row per age with °C (a constant is one row).
4. **Calibration data**: one row per measurement — the **kind** (temperature or vitrinite), the **TVDSS** in metres,
   the **value** and its **uncertainty** (empty: 5 °C for a temperature, 10 % of the value for a reflectance).
   **Import CSV…** reads a file with the columns kind, depth_m, value and optionally sigma and note. **OZTemp…**
   reads the public temperature file of Geoscience Australia (see *Public well temperatures* below), asks for the
   well and adds its temperatures; the rows it added before are replaced. Hold the pointer over a row to see where
   it came from.
5. **Reflectance model**: EASY%Ro, Basin%Ro, Easy%RoV or Easy%RoB (solid bitumen); a model of your own entered from
   a script appears as *The model's own kinetics*. Then **Save and compute**. The summary gives today's heat flow and interface temperature, the temperature and %Ro of
   every horizon, and for each kind of measurement the number of points, the mean difference (model minus measured)
   and its root mean square.
6. **Calibrate the heat flow**, **by its factor** or **by the rift's β**: the value that makes the misfit least is
   found and saved; the summary shows it before and after.
7. Choose the **plots** in the two panes and **Save the plot…** (PDF, DXF, SVG or PNG). **Export the temperatures
   (CSV)…** writes the heat flow, the interface temperature and every horizon's temperature and %Ro at every time
   step.

## How it works

* **Conduction.** The cells of the burial history move and compact with the sediment, so the burial is carried by
  the cells themselves. At every time step the heat equation is solved implicitly through the column: each cell
  exchanges heat with its neighbours through the conductance 1/(h₁/2k₁ + h₂/2k₂), the top cell with the interface,
  and the heat flow enters the bottom cell; the cells' radiogenic heat is added. A newly deposited cell starts at the
  interface temperature.
* **Properties of a cell.** The solid and the water mix by the porosity φ: the conductivity by the geometric mean
  ks^(1−φ)·kw^φ (water 0.62 W/m/K), the heat capacity per volume and the radiogenic heat by the arithmetic means
  (water 4180 J/kg/K). The conductivity of the solid changes with temperature by Sekiguchi (1984), which gives the
  value at 20 °C and lowers good conductors (and raises poor ones slightly) as they warm.
* **Thermal values of the built-in lithologies**, each with its source: conductivity of shale 1.5, chalk 3.6,
  sandstone 5.0, halite 6.5 and basement 3.1 W/m/K (Robertson 1988, USGS Open-File Report 88-441; Fuchs 2013;
  AAPG Search and Discovery 98004; Norden & Förster 2006, AAPG Bulletin 90); specific heat of quartz, calcite and
  halite from Robie & Hemingway (1995, USGS Bulletin 2131); radiogenic heat of the Danish Basin's formations (Fuchs
  2018, Geothermics 76). They are values to start from: the basin's own measurements replace them.
* **The rift** (McKenzie 1978, with the lithosphere of Parsons & Sclater 1977): the lithosphere is stretched by β
  at the rift age and cools afterwards; its heat flow is
  q(t) = (k·Tm/a)·[1 + 2·Σₙ (β/(nπ))·sin(nπ/β)·exp(−n²t/τ)], with a = 125 km, Tm = 1333 °C, k = 3.138 W/m/K and
  τ = a²/(π²κ) ≈ 63 Ma; before the rift it is k·Tm/a = 33.5 mW/m². The crust's radiogenic heat flow is added,
  divided by β after the rift. The same model gives the subsidence: the syn-rift subsidence and the thermal
  subsidence E0·(β/π)·sin(π/β)·(1 − exp(−t/τ)), E0 ≈ 3.2 km (Allen & Allen 2013, ch. 3).
* **Vitrinite reflectance by EASY%Ro** (Sweeney & Burnham 1990): twenty parallel first-order reactions with
  A = 10¹³ s⁻¹ and activation energies from 34 to 72 kcal/mol, whose weights sum to 0.85; the conversion F gives
  %Ro = exp(−1.6 + 3.7·F), from 0.20 % (fresh) to 4.69 %. A model of your own (other frequency factor, energies,
  weights and Ro law, with its source) is integrated the same way, from a script.
* **The other reflectance models**, integrated the same way:
  * **Basin%Ro** (Nielsen, Clausen & McGregor 2017, Basin Research 29 (Suppl. 1): 515–536, table 3), calibrated on
    reflectances of deep wells and laboratory data: A = exp(60.9856) per Ma (about 9.7 × 10¹² s⁻¹), twenty energies
    from 34 to 72 kcal/mol whose weights sum to 0.9215, and %Ro = 0.2104·exp(3.7·F). It reads like EASY%Ro in the
    immature range and lower in the oil window, by up to some 0.35 %Ro, which moves the oil window deeper.
  * **Easy%RoV** (Burnham 2019, Organic Geochemistry 131: 50–59, table 4), Burnham's recalibration for vitrinite:
    A = 2 × 10¹⁵ s⁻¹, nineteen energies from 40 to 76 kcal/mol (weights 0.91), %Ro = 0.223·exp(3.7·F); it reaches
    higher reflectances in the gas window.
  * **Easy%RoB** (Burnham 2019, table 4), for the reflectance of **solid bitumen**: A = 2 × 10¹⁴ s⁻¹, sixteen
    energies from 42 to 72 kcal/mol (weights 1.00), %Ro = 0.150·exp(3.7·F). Solid bitumen reflects less than
    vitrinite while immature and catches up in the oil window; use it when the measurements are of bitumen, in
    rocks without vitrinite.
* **Public well temperatures (OZTemp).** The OZTemp Well Temperature Data of Geoscience Australia (Holgate & Gerner;
  https://pid.geoscience.gov.au/dataset/ga/70604; © Commonwealth of Australia (Geoscience Australia) 2010, released
  under the Creative Commons Attribution 3.0 Australia licence, CC BY 3.0 AU) has about 17 000 open-file temperature
  and gradient records of some 5500 Australian wells. Download the ZIP from that page and choose its
  `OZTemp_data.csv`. Each temperature becomes a calibration row: the depth TVDSS is the depth below the ground or
  sea floor less the elevation (negative offshore, the sea floor); when that depth is missing, the drilled depth is
  taken from the rotary table, less the kelly bushing height and the water depth, and the note says so. The
  uncertainty comes from the kind of measurement: 2 °C for temperature logs, 3 °C for drill-stem and formation
  tests and Horner extrapolations, 5 °C for bottom-hole temperatures stated as corrected and 8 °C for uncorrected
  ones, which read low; the note of each row names the well and the method. The credit above goes with any use of
  the data.
* **The windows** (Peters & Cassa 1994): immature below 0.6 %Ro, early oil 0.6–0.65, peak oil 0.65–0.9, late oil
  0.9–1.35, gas above.
* **The misfit and the calibration.** Each measurement is compared with today's model at its depth; temperatures
  count by their uncertainty, reflectances in logarithm by theirs, and the cost is the mean of the squared
  normalised residuals. The calibration finds the factor (0.2–3) or β (1–20) that makes it least.
* **Bottom-hole temperatures.** Logged soon after drilling, they are colder than the rock; from a script,
  `rf.tempo.thermal.horner(times, temperatures, circulation)` extrapolates them by the Horner plot (Dowdle & Cobb
  1975) to the formation temperature, which then goes into the calibration data.

## What was checked

* **Steady conduction** through a layered column with radiogenic heat against the exact solution, the surface
  temperature plus the integral of q(z)/k(z) over depth: within 0.02 °C.
* **Transient conduction** after a sudden change of the surface temperature against the error-function solution of
  a half-space: within 0.3 °C after 0.1 Ma.
* **EASY%Ro** against an independent adaptive ODE solver of the same reactions (within 0.0001 %Ro) and against the
  closed form at constant temperature; the oil window (0.6 %Ro) near 100 °C at 1.5 °C/Ma, as expected.
* **Basin%Ro** against the claims of its paper, for 2.8 °C/Ma from 20 °C: within 0.015 %Ro of EASY%Ro below
  0.44 %Ro, EASY%Ro up to 0.35 %Ro higher in the oil window (the paper: "up to 0.35"), and the curves crossing near
  1.8 %Ro (the paper: about 1.7). The weights of Basin%Ro, Easy%RoV and Easy%RoB sum to their published 0.9215, 0.91
  and 1.00.
* **OZTemp**: an extract of four wells of the real file (with its credit) is read in the tests: the offshore depths
  are measured from the sea floor, every row has its uncertainty and note, and a second import replaces the first.
* **The rift**: the heat flow before the rift and long after it equals 33.5 mW/m²; the thermal subsidence equals its
  formula; a β of 2.7 is found back from its own subsidence.
* **The ILLUSTRATIVE basin**: its measurements were drawn from a known heat flow (factor 1) with errors of 3 °C and
  6 %. Put off to a factor of 0.7, the calibration brings it back to 1.03, and the misfit falls about a
  hundredfold; the reflectance of every horizon never decreases through time.
* **What the data cannot tell**: today's temperatures and reflectances constrain the recent heat flow well and the
  old heat flow little; in the ILLUSTRATIVE basin, β calibrated from them alone comes out near 1.8 when the truth is
  2.0. Fitting β to the subsidence is an independent estimate; in the ILLUSTRATIVE basin, whose water depths were
  drawn by hand and not from a rift, it gives 1.62 with an RMS of 650 m — a large RMS says the subsidence is not that
  of a simple rift, and β should then come from other evidence.

## From a script

```python
m = prj.tempo_example()                       # ILLUSTRATIVE
m.set_thermal(heat_flow_mode="rift", rift={"beta": 2.0, "age_ma": 130.0, "q_crust": 25.0},
              swit=[[130, 25], [66, 8], [0, 4]])
th = m.thermal()
print(th.horizon("Top Salt")[1][-1])          # %Ro of Top Salt today
print(th.misfit()["by_kind"])                 # n, bias and RMS of each kind of measurement
m.set_thermal(hf_scale=0.8)
print(m.calibrate_heat_flow())                # the factor before and after, the misfits
print(m.fit_rift())                           # β from the subsidence
m.write_plot("isotherms.pdf", kind="burial_temperature")
m.write_plot("maturity.svg", kind="maturity", lang="pt")
m.write_thermal_csv("thermal.csv")
print(prj.reflectance_models())               # easy, basin, easy_v, easy_b with their sources
m.set_thermal(vr_model="basin")               # Basin%Ro (Nielsen et al. 2017)
print(prj.oztemp_wells("OZTemp_data.csv", near=(-38.4, 141.6, 50)))   # wells within 50 km
m.use_oztemp("OZTemp_data.csv", "Portland 10", uncorrected=False)    # without the uncorrected BHT
```

## Limits and common problems

* The history is that of one point (1D); the thermal history along a section comes in 2.6.0 and over maps in 2.7.0.
* The heat flow is given at the base of the sediments; the basement below is not part of the conduction, so the
  blanketing of fast sedimentation acts within the sediments only.
* The conductivity of water and the heat capacities do not change with temperature; the solid's conductivity does.
* Four reflectance models are built in; others (such as Easy%RoDL) are entered as a model of your own, from a
  script.
* OZTemp's uncorrected bottom-hole temperatures read low, and some of its depths are taken from the rotary table:
  leave the uncorrected ones out (from a script, `uncorrected=False`) or correct them with the Horner plot first,
  and check the depths of the rows whose note says so.
* A calibration point below the deepest cell or above the sea floor is left out and counted in a warning.

## Coverage

COVERAGE PMB2 (thermal properties of the lithologies), PMC3 (heat flow through time: constant, trends, maps), PMC4
(crustal model of a rift), PMC5 (sediment–water interface temperature), PMC6 (transient conduction), PMD1
(calibration data with statistics), PMD2 (EASY%Ro), PMD3 (other vitrinite models: Basin%Ro, Easy%RoV, Easy%RoB and
models entered by the user, 2.14.1), PMD4 (heat-flow calibration) — RockFace Tempo 2.3.0 and 2.14.1.
