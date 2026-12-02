# RockFace Tempo: kinetics from pyrolysis

## What it is for

The generation of petroleum in a basin model depends on the kinetics of the source rock: how fast its kerogen breaks
down at each temperature. The library of RockFace Tempo has published kinetics for the usual kerogen types, but a
source rock is best described by its own. The **Pyrolysis kinetics** tab fits them to laboratory pyrolyses of the
sample at several heating rates:

* **The Kissinger line** — how the temperature of the maximum generation rate moves with the heating rate gives a
  central activation energy and a first frequency factor (Kissinger 1957).
* **Two models** — parallel first-order reactions with one frequency factor A and a **discrete** distribution of
  activation energies (one every 1 kcal/mol) or a **Gaussian** one (a mean and a standard deviation), the two models of
  Burnham & Braun (1999), fitted to all the curves at once.
* **The basin** — the fitted models read at a geological heating rate (2 °C/Ma by default) beside a model of the
  library: the temperatures of 10, 50 and 90 % of transformation.
* **The project's kinetics** — the chosen fit is kept among the project's kinetics, where the **Generation** tab and
  the 2D and 3D models offer it like the library's.

## Before you start

* **Programmed pyrolyses of one sample** at three or more constant heating rates, over a factor of ten or more (for
  example 1, 3, 10 and 30 K/min), each a curve of the generation rate (the S2 signal) against the **temperature of the
  sample**, complete from before the start to after the end of the peak.
* A **CSV file** with one row per point and three columns: `heating_rate_k_min`, `temperature_c` and `signal` (comma,
  semicolon or tab; other usual names such as "Heating rate (K/min)", "Temperature (°C)" and "S2" are understood; lines
  starting with # are notes).
* No data yet? **ILLUSTRATIVE set** on this tab: four curves at 1, 3, 10 and 30 K/min computed from the library's
  generic type II kinetics (Burnham), with a sloping baseline and a noise of 1 % of the peak. Fitting them should give
  that model back.

## Step by step

1. **Pyrolysis kinetics** tab, **Import CSV…** (or **ILLUSTRATIVE set**). The set is kept in the project and chosen in
   **Pyrolysis set**; it is fitted as soon as it is chosen.
2. The **Runs** table lists each heating rate with its points, its temperature range, its measured Tmax (the
   temperature of the maximum rate) and the Tmax and misfit of each fit.
3. **Fit**: the **Energy step** of the discrete distribution (1 kcal/mol by default); the **Frequency factor A** — empty
   for the A of the smallest misfit, or a value to impose; a **Temperature correction** added to every temperature (the
   difference between the oven and the sample, if the laboratory gave it); the **Geological heating rate**; the model
   of the library to **Compare with**. **Fit**.
4. The text gives the Kissinger energy and A, each fit's A, mean energy and spread, its misfit (root mean square of
   the differences, in % of the mean peak) and R², the temperatures of 10, 50 and 90 % of transformation at the
   geological rate, the difference between the two fits there, the fit of the smaller misfit, and the warnings.
5. The plots: **Pyrolysis curves and fit** (choose the distribution beside it), **Activation energies**, **Kissinger
   plot** and **At the geological heating rate**. **Save the plot…** writes them as PDF, SVG, DXF or PNG.
6. **Keep as kinetics of the project**: a **Name**, the **Distribution** (the one of the smaller misfit is proposed)
   and the **Phase** of what it generates (oil, or gas for a gas-prone rock). **Save kinetics**. The source of the new
   kinetics says which set, rates and method gave it (ILLUSTRATIVE when the set is). **Curves CSV…** writes the
   measured and fitted curves.

## How it works

* **The curves.** From each curve the straight line between the means of its first and last three points is
  subtracted, negative values are set to zero, and the curve is divided by its area: it becomes dα/dT, the fraction of
  the potential converted per degree. The curves are compared every 2 °C. Tmax is the top of a parabola fitted to the
  points above 80 % of the peak.
* **The reactions.** Each energy E is a first-order reaction k = A·e^(−E/RT). Heated at the rate β from 100 °C, its
  converted fraction is α = 1 − e^(−I), where I is the sum of k·ΔT/β over steps of 0.5 °C (trapezoids), and its rate is
  dα/dT = (k/β)·e^(−I). A model's rate is the weighted sum of its reactions'.
* **Kissinger.** At the maximum rate of a first-order reaction ln(β/Tm²) = ln(AR/E) − E/(R·Tm) (β in K/s, Tm in K): the
  slope of the straight line through the runs gives E, its intercept A. For a distribution of energies this is a
  central energy and a starting value of A, not the model.
* **Discrete distribution.** For a given A the energies are those whose reactions peak inside the curves (two steps more
  each side), and their weights are found by non-negative least squares on all the curves at once (Lawson & Hanson
  1974). Weights below 0.5 % are taken as noise, dropped, and the others fitted again. A is the one of the smallest
  misfit: log A every 0.25 within ±3 of Kissinger's, then refined.
* **Gaussian distribution.** A, the mean and the standard deviation fitted by non-linear least squares from the
  discrete fit; the distribution is cut every σ/8 over ±3.5σ. Kept in the project as a mean and a standard deviation.
* **The basin.** Each model is heated at the geological rate from 0 °C with the integration of the kinetics library,
  and the temperatures of 10, 50 and 90 % of transformation are read (Ungerer & Pelet 1987). The laboratory heats some
  ten orders of magnitude faster, so small differences of A and E in the laboratory become large ones in the basin.
* **Warnings.** Fewer than three heating rates; rates over less than a factor of ten; a curve with more than 5 % of its
  peak at one end (cut, or a wrong baseline); Kissinger points off a straight line (r² below 0.99); a misfit above
  5 %; the two fits more than 5 °C apart at 50 % in the basin.

## What was checked

* **The integration** agrees with the library's (used by the basin models) within 0.0001 of conversion from 100 to
  600 °C at 10 K/min, and the rate integrates to the conversion.
* **A single reaction** (A = 10¹⁴ s⁻¹, 52 kcal/mol) at 2, 5, 15 and 50 K/min: Kissinger gives 52.01 kcal/mol and
  log A = 14.02; the discrete fit log A = 14.00 and 52.01 kcal/mol with a spread of 0.07; the Gaussian a σ of 0.05.
* **The ILLUSTRATIVE set without noise** gives back the generic type II kinetics: A = 3.004·10¹³ s⁻¹ (3·10¹³), weights
  0.05, 0.15, 0.45, 0.20, 0.10 and 0.05 at 49–54 kcal/mol, misfit 0.005 %; 50 % of transformation at 2 °C/Ma at
  131.6 °C, like the model.
* **With 1 % noise**: Kissinger 50.7 kcal/mol and 2.4·10¹³ s⁻¹; discrete A = 3.1·10¹³ s⁻¹, 51.4 ± 1.1 kcal/mol, misfit
  1.0 %; Gaussian A = 3.5·10¹³ s⁻¹, 51.5 ± 1.1 kcal/mol, misfit 1.3 %; the Tmax of every run within 0.6 °C; at
  2 °C/Ma 117 / 132 / 147 °C (discrete) and 117 / 132 / 147 °C (the model), the two fits 0.5 °C apart at 50 %.
* **Why several rates**: the 10 K/min curve alone is fitted about equally well (misfit 0.8–1.2 %) with A = 10¹¹, 10¹³
  or 10¹⁶ s⁻¹, which put 50 % of transformation at 103, 126 and 156 °C in the basin. With only the 3 and 10 K/min runs
  the discrete fit is 1 °C and the Gaussian 3 °C off at 50 %, and both warnings are given.

## From a script

```python
import rockface.api as rf
prj = rf.create("kinetics.rockface")
prj.example_pyrolysis()                                    # ILLUSTRATIVE
s = prj.read_pyrolysis("my_sample.csv", sample="Shale A")  # or: your own runs
r = prj.fit_pyrolysis(s["name"], reference="llnl_type2")   # A=…, step=1.0, t_offset=0.0, geo_rate=2.0
print(r.kissinger["E"], r.kissinger["A"])
for name, f in r.fits.items():
    print(name, f.A, f.mean_e, f.sd_e, f.rms_pct)
print(r.geo["models"], r.issues, r.run_rows())
prj.save_pyrolysis_kinetics(r, "Shale A", method="discrete", phase="oil")
prj.pyrolysis_plot(r, "curves.pdf", "py_curves", method="gaussian")
prj.write_pyrolysis_fit_csv(r, "fit.csv")

print(rf.tempo.pyrolysis.extrapolate({"a": prj.kinetics_model("Shale A")}, rate_c_per_ma=5.0)["models"])
```

## Limits and common problems

* **The temperature of the sample.** The fit uses the temperatures given. The oven of an instrument can differ from the
  sample by several degrees, and differently at each heating rate; a constant **Temperature correction** helps only when
  the difference is the same for all runs. Kissinger points off a straight line are the usual sign.
* **One frequency factor.** Both models share one A for all energies, as in the library. Models with A varying with E
  (ln A = a + b·E) and models of several components (oil and gas, or with the cracking of the oil) are entered by
  hand in the kinetics editor of the Generation tab.
* **Bulk generation.** The fit describes the total generation of the S2 signal, kept as one component of the chosen
  phase; the split between oil and gas needs other experiments (closed-system pyrolysis).
* **The discrete distribution** follows the data closely and can show isolated weights; the Gaussian is smoother. When
  they differ much in the basin, the data do not fix the kinetics: add heating rates.
* **Mineral matrix and closed systems.** Open-system pyrolyses of whole rock are fitted as they are; effects of the
  matrix, of retention or of pressure are not modelled.

## Coverage

COVERAGE TMI3 (kinetics from pyrolysis: activation energies fitted to laboratory pyrolyses at several heating rates)
— the third of RockFace Tempo's innovations, 2.14.0.
