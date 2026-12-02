# RockFace Tempo: from the thin section to the basin

## What it is for

A basin model predicts what the rocks should look like today: how compacted, how cemented, how hot they were and
when. The petrographer has the answer in the thin sections. The **Thin sections** tab puts the two side by side and
lets the thin sections calibrate the model:

* **Compaction and cementation** — the intergranular volume (IGV) and the quartz cement of the descriptions of
  RockFace Petro, and the plug porosities, beside the model's mechanical porosity, cement and porosity at the
  samples' depths; the sandstone's compaction and quartz cementation fitted to them.
* **Dated cements as paleotemperatures** — a cement dated by U-Pb in RockFace Atlas, with its temperature from fluid
  inclusions or clumped isotopes, is a point of temperature at an age; without a temperature, the regime of the
  phase in the paragenetic sequence bounds it. The points join the thermal calibration.
* **The sample through time** — its temperature, its porosity and its cement since deposition, the dated phases on
  that path, and the sample's paragenetic sequence laid on the time of its burial history.

## Before you start

* A **1D model at a well** that runs (*RockFace Tempo: the burial history* and the following pages).
* **Samples of that well with a depth** (top, base, corrected or adjusted depth) and their descriptions in RockFace
  Petro: the composition with the intergranular porosity and the cements (point counted or estimated), the grain
  size in the microscopic description, the paragenetic relations and regimes (*Diagenesis: environments, paragenetic sequence and knowledge
  graph*).
* Optional: the plug porosity (**Analyses → Conventional petrophysics**); the fluid inclusions of the cements, spot
  analyses in RockFace Atlas with their Th and the host mineral (*Spot analyses: geochemistry, dating and fluid
  inclusions*); **Clumped isotopes** (Δ47) with the **Phase measured** (*Analyses and analysis requests*) or as a
  spot with a value Δ47; the U-Pb ages of the cements saved in RockFace Atlas (*U-Pb dating on the Tera-Wasserburg
  diagram*).
* No samples yet? **ILLUSTRATIVE basin** in the toolbar, then **ILLUSTRATIVE thin sections** on this tab: eight
  invented samples of the well ILLUSTRATIVE-T1, drawn from a known truth, with two dated cements.

## Step by step

1. **Thin sections** tab, **Model**: a 1D model at a well. The table lists the samples of the well by depth: MD and
   TVDSS, the layer, the IGV, the quartz cement and the porosity of the thin sections (% of the rock) beside the
   model's.
2. **Dated phases** lists every saved age of a phase of these samples: the age with its 1σ, the temperature with its
   1σ (or a bound, ≤ 70 or ≥ 70 °C), where the temperature comes from, and the model's temperature of the sample at
   that age.
3. **Use in the calibration** writes the thin sections' rows — IGV, quartz cement and porosity of the samples in
   sandstone, the paleotemperatures — into the model's calibration table. Written again, they replace the earlier
   ones; the rows typed by hand stay. **Temperature and maturity → Calibrate the heat flow** and **Uncertainty and
   risk → Calibration** then use them.
4. **Fit compaction**, **Fit cementation** or **Fit both**: the sandstone's Athy coefficient fitted to the IGVs; its
   coated fraction and the temperature where quartz cement starts fitted to the cements, with the quartz fraction
   and the grain size measured in the thin sections. The table and the plots show the fitted model; nothing is saved.
5. **Adopt in the model** writes the adjustment into the model (the lithology of the library is not changed);
   **Remove the adjustment** goes back to the library.
6. The plots: **Thin sections against depth**, **Compaction and cementation (COPL–CEPL)**, **A sample through time**
   and **Paragenetic sequence through time** (choose the sample beside them). **CSV…** writes the table.

## How it works

* **What a thin section gives.** The means of each sample's descriptions: IGV = intergranular porosity +
  intergranular cement + depositional matrix (Paxton et al. 2002); COPL and CEPL, the porosity lost by compaction and
  by cementation with an initial porosity of 40 % (Lundegard 1992); the quartz cement (overgrowths and pore-filling
  quartz); the quartz fraction of the framework; the grain size (the first mode, else the middle of its class).
* **What the model gives.** The mechanical porosity of the cell that holds the sample (the pore space before cement:
  the model's IGV), its quartz cement (Walderhaug 1996: precipitation on the detrital quartz above a start
  temperature, at a rate that grows tenfold every 45 °C) and its porosity.
* **Fits.** Compaction: a factor on the Athy coefficient c of the lithology (φ = φ0·exp(−c·z), Sclater & Christie
  1980) that makes the squared misfit to the IGVs least. Cementation: the coated fraction of the quartz surface and
  the start temperature (Walderhaug's 70–80 °C) that make the misfit to the quartz cements least, with the quartz
  fraction and the grain size of the thin sections. The result is the model's own adjustment of the lithology,
  applied wherever the model uses it.
* **Paleothermometers.** Fluid inclusions: the mean homogenization temperature Th of the inclusions in a host
  mineral (the secondary ones left out: they postdate their host), a minimum of the trapping temperature and close
  to it for the gas-saturated waters of most diagenetic cements (Goldstein & Reynolds 1994); its uncertainty the
  spread of the inclusions, at least 5 °C. Clumped isotopes: the temperature given, or from Δ47 by Δ47 =
  0.0391·10⁶/T² + 0.154 (T in K, I-CDES; Anderson et al. 2021), 8 °C. A measurement pairs with a dated phase when
  it is on that mineral (or names none).
* **A temperature at an age.** The model follows the cell that holds the sample today back through its burial and
  takes its temperature at the age; the uncertainty of the age is carried through the heating rate of that cell
  (σ² = σT² + (dT/dt·σage)²). Without a temperature, a phase set eodiagenetic must have formed below about 70 °C and
  a mesodiagenetic one above it (Morad, Ketzer & De Ros 2000) — a bound with a softness of 10 °C.
* **Checks.** A dated phase older than its rock, a phase formed outside its regime's temperatures by more than the
  softness, a paleotemperature more than 2σ from the model, two dated phases in the opposite order of the sequence.

## What was checked

* **The thermometer**: Δ47 = 0.5939 ‰ at 25 °C, and temperature → Δ47 → temperature exactly.
* **The paleotemperature points**: a point at the model's own temperature of the cell has no residual; 10 °C off with
  σ = 5 °C gives a normalised residual of 2; a bound is met with no residual; an age with an uncertainty widens σ
  by the heating rate; a cell not yet deposited at the age gives no value.
* **The adjustment**: a larger Athy coefficient lowers the mechanical porosity of the sandstone and leaves the shale
  above unchanged; a lower start temperature puts quartz cement where there was none; the library is not changed.
* **ILLUSTRATIVE thin sections** (the truth: the sandstone's c × 1.35, uncoated quartz of 0.10 mm, cement from
  65 °C; two cements dated at 85 and 4 Ma): the IGVs read back within half a percent and the cements within a
  counted point (0.33 %); quartz fraction 0.78 and grain size 0.105 mm; the U-Pb ages 86.0 ± 2.0 Ma and
  3.98 ± 0.10 Ma (2σ); before any fit the model is 4.3 % above the IGVs and has no cement. **Fit both** (69 runs,
  under a minute): c 0.27 → 0.369 1/km (× 1.37), start 62.7 °C, coated fraction 0.0; the IGVs then within 1.2 % RMS
  and the cements within 0.1 %.
* **The heat flow from the dated cements alone**: with the heat flow put off to 0.8 of the model's, the five
  paleotemperatures bring it back to 0.998.
* **The sequence**: the early calcite before the quartz, the dated calcite at about 85 Ma, the deepest sample
  entering the mesodiagenetic temperatures at 3.0 Ma; no check raised; a phase moved older than its rock is reported.

## From a script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
m.example_thin_sections()                                  # ILLUSTRATIVE samples of its well
for s in m.thin_sections():
    print(s["name"], s["tvdss"], s["igv"], s["quartz_cement"], s["plug_porosity"])
print(m.dated_phases())
f = m.fit_thin_sections("both")
print(f["c_factor"], f["t_cement_after"], f["before"], f["after"])
m.adopt_lithology_adjust(f["adjust"])
m.use_thin_sections()                                      # the rows into the calibration table
print(m.calibrate_heat_flow())
c = m.compare_thin_sections()
print(c.misfit(), c.checks())
m.thin_section_plot(c, "sequence.pdf", "petro_sequence", sample="ILL-T1-08")
```

## Limits and common problems

* The IGV compares with the model's mechanical porosity only in sandstones of rigid grains: ductile grains,
  pseudomatrix and early cements that held the grains apart make it larger than compaction alone would; leave such
  samples out of the fit (or fit their own lithology).
* The model knows only quartz cement: carbonate, clay and other cements count in the thin sections' CEPL but not in
  the model's.
* One sandstone at a time: samples in several lithologies are fitted one model per lithology.
* The start of cementation and the coated fraction are poorly told apart when there is little cement; look at the
  cements against depth before trusting them.
* Th is a minimum of the trapping temperature; with little gas in the water a pressure correction may be needed.
  The 70 °C between eo- and mesodiagenesis is an approximate limit, used as a soft bound.

## Coverage

COVERAGE TMI1 (from the thin section to the basin: the petrography and the dated cements of the samples calibrating
the basin model) — the first of RockFace Tempo's innovations, 2.12.0.
