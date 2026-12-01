# RockFace Tempo: uncertainty, risk, Bayesian calibration and scenarios

## What it is for

A basin model is built from numbers nobody knows exactly: the heat flow of the past, the thickness eroded at an
unconformity, the kinetics of the source rock. One run gives one answer; the **Uncertainty and risk** tab gives the
range of answers those doubts allow, and how likely each is:

* **Parameters with distributions** — the heat flow, the stretching factor of a rift, the temperature of the sea
  floor, an eroded thickness, a layer's thickness or lithology, a source rock's TOC, HI and kinetics, the
  permeability — each with a distribution of its possible values.
* **Monte Carlo and Latin hypercube runs** — the model run again and again with values drawn from the distributions;
  the statistics of every result (P10, P50, P90), what drives it (sensitivity and tornado), the probability of
  exceeding a threshold and, on sections and 3D models, **risk maps**.
* **Fluid risk** — the probability that the petroleum is gas, oil, or that there is no charge.
* **Bayesian calibration** — the values of the parameters that agree with the measured temperatures, reflectances,
  pressures and porosities, with their uncertainty, by a Markov chain.
* **Scenarios** — named alternatives on the same model (another heat flow, columns coupled or one by one, another
  migration method, another reflectance model) run and compared with the model as it is.

## Before you start

* A **1D model**, a **section** or a **3D model** that runs (*RockFace Tempo: the burial history* and the following
  pages); **ILLUSTRATIVE basin** in the toolbar writes invented ones with calibration data.
* For the source rock's parameters and the outputs of generation: a source rock with TOC, HI and kinetics
  (*generation and expulsion*). For the calibration: measured data in the model (*temperature and maturity*).
* Every run is a full run of the model: a 1D model takes about a second, a section or a 3D model much longer (use
  **Columns: each column on its own** to sample them faster).

## Step by step

1. **Uncertainty and risk** tab, **Model**: the model to study.
2. **Parameters**: **Suggest parameters and outputs** fills the table with a starting set; change it or add rows with
   **+**: the parameter (for example `heat_flow`, `erosion:Top Oligocene`, `kinetics:Base Salt`), the distribution
   and its numbers — the columns are, by distribution, *low, mode, high* (triangular), *low, high* (uniform), *mean,
   standard deviation* and optional *low, high* limits (normal), *P10, P90* (log-normal), *value* (fixed); for a
   lithology or values with weights, the last column as `shale:2; sandstone:1`.
3. **Outputs**: tick what to follow — today's temperature or reflectance at a horizon, the highest temperature, the
   deepest burial, the overpressure; a source rock's transformation ratio, oil and gas expelled, onset and peak of
   expulsion; the fluid at a reservoir's top (`gas:`, with API and GOR); the calibration misfit.
4. **Runs**: the number of runs, **Latin hypercube** or **Monte Carlo**, the seed (the same seed gives the same
   runs), for sections and 3D models the columns and **Run the migration in every run**, the processes; **Run the
   uncertainty**. The summary lists P10, P50 and P90 of every output beside the base run; the pane draws the
   distribution of an output, the sensitivity, the bands of temperature and reflectance, the transformation through
   time, the risk map (with its **threshold**) and the fluid risk.
5. **Tornado (one parameter at a time)**: each parameter at its P10 and its P90, the others at the model's own
   values.
6. **Calibration**: the steps of the chain and those of its burn-in; **Calibrate (Bayesian)** runs it on the
   numeric parameters of heat flow, β, interface temperature, erosions, thicknesses and permeability. The pane
   draws each parameter's prior and posterior and the chain; **Adopt the best sample** or **Adopt the posterior
   medians** write those values into the model.
7. **Scenarios**: **+** adds one — its name, the coupling of the columns, the migration method, the reflectance
   model and its values (`heat_flow=1.15; erosion:Top Oligocene=500`); **Run and compare the scenarios**.
8. **Save the settings** keeps everything in the model; **Export the table (CSV)** writes the runs, the swings, the
   chain or the comparison.

## How it works

* **Parameters.** Each run changes a copy of the model, never the model: `heat_flow` multiplies the heat flow
  whatever its mode; `beta` sets the rift's stretching factor (along a section or on a map the lateral values are
  scaled by the same ratio); `swit` shifts the interface temperature at every age; `erosion` sets the thickness
  removed (profiles and maps scaled by the same ratio); `kinetics` shifts every activation energy of the source rock
  — an error of 1 kcal/mol in the energies is of the order of what measured kinetics carry (Peters et al. 2018);
  `perm` multiplies every permeability.
* **Distributions.** Triangular, uniform, normal (truncated when given limits), log-normal by its P10 and P90 (the
  logarithm normal with mean (ln P10 + ln P90)/2 and standard deviation (ln P90 − ln P10)/2.563), fixed, values with
  weights.
* **Sampling.** Monte Carlo draws every value at random. The **Latin hypercube** cuts each parameter's probability
  into as many equal strata as runs and takes one value in each, pairing the strata at random (McKay, Beckman &
  Conover 1979): the same spread with fewer runs.
* **Statistics.** P10 is the value that 10 % of the runs fall below, P90 the one 90 % fall below (the convention of
  the rest of RockFace); the probability of exceeding a threshold is the share of the runs above it, and on a map it
  is computed at every node.
* **Sensitivity.** Spearman's rank correlation between each parameter and the output over the runs (Saltelli et al.
  2008; Helton & Davis 2003): near ±1 the output follows the parameter; with n runs a value below about 2/√n is
  noise. The tornado moves one parameter at a time.
* **Fluid.** In a 1D model the expelled oil and gas of each run, split into components as in the migration settings,
  is flashed at the reservoir's top today: gas when the vapour takes more volume than the liquid. In sections and 3D
  models the accumulations of each run's migration give the same.
* **Bayesian calibration.** The chain moves in the space of the parameters' cumulative probabilities, where the
  prior is uniform, so the posterior is the prior times the likelihood exp(−½ Σ r²) — r the residuals of the
  calibration data divided by their uncertainties, the reflectances in logarithm. Random-walk Metropolis (Metropolis
  et al. 1953; Hastings 1970), reflected at the bounds; the step adapts during the burn-in towards an acceptance near
  0.3 (Roberts, Gelman & Gilks 1997). The way of quantifying the uncertainty of a basin model follows Hantschel &
  Kauerauf (2009), ch. 7.
* **Scenarios.** The base and each scenario run with the same outputs: the values written on a copy, the coupling
  (`1d` multi-1D, `2d`/`3d` coupled), the migration method and the reflectance model chosen per scenario.

## What was checked

* **Distributions**: the triangular, the truncated normal and the log-normal give the percentiles of SciPy's; the
  log-normal's P10 and P90 are the numbers given and its median their geometric mean; values with weights 3:1 are
  chosen in that proportion. The Latin hypercube puts exactly one of 25 runs in each of the 25 strata of every
  parameter, and the same seed gives the same runs.
* **The sampler**: on a known Gaussian target in two dimensions (means 0.3 and 0.6, deviations 0.05 and 0.1) the
  chain of 6000 steps recovers the means within 0.015 and the deviations within 12 %, with an acceptance between 0.2
  and 0.5.
* **Runs**: with the heat flow from 0.8 to 1.2 times the model's, the source rock's temperature grows with it in
  every run (Spearman's ρ = 1) and its TOC does not move it; P10, P50 and P90 are the percentiles of the runs.
* **ILLUSTRATIVE basin, 40 Latin hypercube runs of the suggested parameters** (two processes, 29 s): the
  transformation ratio of the source rock today P10 27.7 %, P50 39.9 %, P90 55.0 % (the base run 40.5 %); its
  reflectance P10–P90 0.51–0.61 %Ro, with a probability of 0.18 of exceeding 0.6 %Ro; oil expelled P10–P90 7.1–20.2
  t/m². The kinetics (ρ −0.64) and the heat flow (ρ +0.39) drive the transformation; the tornado agrees (25.4 to 56.6 %
  for the kinetics from +1.3 to −1.3 kcal/mol, 27.3 to 53.3 % for the heat flow) and shows that TOC, HI and the
  permeability do not move it. Every run expels oil at the reservoir (probability of gas 0).
* **Bayesian calibration**: the ILLUSTRATIVE data were made with the model's own heat flow; with a prior from 0.6 to
  1.4 times it, 70 steps give a posterior P10–P90 of 1.01–1.05 (P50 1.02) and lower the misfit from 0.34 to 0.27.
  Adopting values writes them into the model (β and the eroded thickness read back).
* **Scenarios**: a hotter scenario is hotter and a colder one colder than the base; a scenario with no change gives
  the base's numbers.
* **A section with migration** (multi-1D, two runs): the reflectance map of every run, the probability of exceeding
  0.6 %Ro equal to the share of the runs at every column, the accumulations of each run and their fluid.

## From a script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
m.suggest_risk(save=True)
r = m.uncertainty(n=40, method="lhs", seed=1)
for row in r.table():
    print(row["output"], row["p10"], row["p50"], row["p90"])
print(r.sensitivity("tr:Base Salt")[:3], r.exceedance("ro:Base Salt", 0.6), r.fluid())
t = m.tornado(outputs=["tr:Base Salt"])
c = m.calibrate_bayes(parameters=[{"key": "heat_flow", "dist": "uniform", "lo": 0.6, "hi": 1.4}], steps=300)
print(c.table(), c.misfit())
m.set_risk(scenarios=[{"name": "Hot", "values": {"heat_flow": 1.15}}])
print(m.scenarios().table())
m.risk_plot(r, "bands.pdf", "risk_profiles")
```

## Limits and common problems

* Every run is a full model run: hundreds of runs of a coupled 3D model take hours; sample sections and 3D models
  column by column, and keep the coupled run for the base.
* The parameters are independent: correlations between them (for example a hotter past and less erosion) are not
  sampled.
* The calibration works on 1D models and on the parameters that change the burial, the temperature and the pressure;
  the chain is short by default — look at the trace before trusting a posterior.
* The composition of the expelled petroleum comes from the split of the kinetics' oil and gas, the same in every run:
  the fluid risk follows the amounts of oil and gas, and the API gravity barely changes.
* With few runs the percentiles and the rank correlations are rough; a rank correlation below about 2/√n is noise.

## Coverage

COVERAGE PMI1 (distributions on the parameters), PMI2 (statistics and risk of the results, risk maps, Bayesian
calibration), PMI3 (fluid risk) and PMI4 (several simulation methods and scenarios on the same model) — RockFace
Tempo 2.11.0.
