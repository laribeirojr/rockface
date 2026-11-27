# MC → Scan: the spectral profile (multi-energy and dual-energy segmentation)

## What it is for

Tell minerals apart by **how their X-ray attenuation changes with the energy**. Two minerals can look the same at
one tube voltage, but the photoelectric part of the attenuation, which grows quickly with the atomic number, falls
fast as the energy rises, while Compton scattering, which follows the electron density, hardly changes. A
**multi-energy scan** of one cross-section (one slice per voltage) finds which classes the sample has; two **dual-
energy volumes** of the whole sample give the 3D segmentation. Each class gets its electron density, effective
atomic number (Zeff), density and a suggested mineral.

## Before you start

* **Part 1:** the multi-energy scan imported as a volume whose slices are the voltages (MC → Import), and, if you have
  it, a segmentation of the sample's region (SOI) on that slice. Standards of known formula and density scanned
  beside the sample (by default Teflon, quartz and aluminium, the reference cups of MC → More) calibrate the
  properties.
* **Part 2:** two volumes of the same size, one per voltage (preferably aligned), a segmentation of the region of
  interest, and either a segmentation of the references (one segment named *Air* and one per standard, named as in
  the table) or nothing — they can be found outside the region.

## Step by step

**Part 1 — multi-energy scan**

1. Open the multi-energy volume; **MC → Scan → Spectral profile — multi-energy scan**.
2. Type the **Energy of the first and last slice (kV)**; the slices between are evenly spaced. **Slices used** leaves
   out noisy or saturated ends (three at least).
3. Choose the **Exponent b** (−3.5 by default; −3 to −3.5 is usual) or tick **Estimate from the standards**.
4. Choose the **Region of interest** and keep **Calibrate with the standards** ticked; edit the table of standards
   (name, formula, density). The standards are **found outside the region**, or taken from the segments of the
   **Standards segmentation** named after them.
5. Choose the **Method**, the number of **Clusters** and the **Minimum confidence**; **Cluster and segment**. A
   segmentation of the slice is made; the classes, their share, density and Zeff and the suggested mineral are
   listed; the plot shows the (c, a) plane with a 2σ ellipse per class.
6. **Name the segments after the minerals** renames the segments (repeated names are numbered). **Check
   stability** repeats the clustering with small changes and makes a map of the agreement.

**Part 2 — dual energy 3D**

1. In **Spectral profile — dual energy 3D** choose the **First** and **Second energy volume**, the **Region of
   interest** and the **References** (a segmentation, or *Find them outside the region*).
2. Choose the **Method**: *Cluster the 3D volumes* (give the number of **Clusters**; count the pores too), or
   *Classes of the multi-energy scan* (choose the **Classes from segmentation** made in Part 1 and the **Multi-energy
   scan**).
3. **Segment the 3D volumes**. The report gives where the scan's slice was found and its correlation, how well the
   references fit, and the properties of each class; **Export the properties (CSV)** saves the table.

## Options

| Field | What it changes |
|---|---|
| Energy of the first and last slice | The voltage of each slice of the multi-energy volume |
| Slices used | The energies used in the fit |
| Exponent b | The energy exponent of the photoelectric part; changing it reshapes the (c, a) plane |
| Region of interest | Only its pixels are clustered; the standards are searched outside it |
| Standards | Name, formula (e.g. `CaMg(CO3)2`, `CaSO4·2H2O`) and density (g/cm³) |
| Method | Gaussian mixture, k-means, or hierarchical (Ward, average, complete — on a sample of 4000 pixels); every method ends as one Gaussian per cluster |
| Clusters | 2–16 (Part 1), 2–12 (Part 2) |
| Minimum confidence | Pixels whose most probable class is below it stay without a class (90 % by default in Part 1, 0 % in Part 2) |
| References | Air and standards in the dual-energy volumes |

## How it works

* **The fit** (Alvarez & Macovski 1976): in each pixel the attenuation above the air is fitted by
  `a·(E/E₀)^b + c`, E₀ the lowest energy used. `c` follows the electron density ρe; `a` grows with ρe and quickly
  with Zeff. The air is the darkest tenth of the pixels outside the region.
* **The calibration** (Rutherford, Pullan & Isherwood 1976): with the standards, `c = β·ρe` and
  `a/c = K·Zeff^n`. ρe of a formula is density × Σ nZ / Σ nA (mol e⁻/cm³); Zeff is (Σ fᵢ Zᵢ^2.94)^(1/2.94), fᵢ the
  share of electrons of each element (Spiers 1946); the density is ρe / 0.4995. A standard more than 8 % off the
  calibration is flagged. When the standards are searched outside the region, the clusters of the outside spectra are
  assigned to the standards in the order that calibrates best.
* **The minerals**: the reference mineral nearest in Zeff and density (quartz, calcite, aragonite, dolomite,
  ankerite, siderite, anhydrite, gypsum, pyrite, barite; Deer, Howie & Zussman 2013), or *Pores* below 0.8 g/cm³.
* **Dual energy**: the grey value at voltage k is `air_k + S_k·ρe + T_k·ρe·Zeff^n`, linear in S_k and T_k, so the air
  and the standards fit it without the energies (n is searched with three standards or more); each voxel's ρe and
  Zeff come from the 2×2 system. Found automatically, the air is the darker half of the outside voxels and the
  standards are its connected regions (eroded one voxel), assigned in the order that fits best.
* **Classes of the scan in 3D**: the mean of the highest energies of the scan, scaled by the ratio of the pixel
  sizes, is located in the first volume by normalized cross-correlation (Lewis 1995), every 0.4 mm and then slice by
  slice; each class, eroded by three pixels, gives a Gaussian of the two grey values (outliers beyond 3.5σ out), and
  every voxel goes to its most probable Gaussian.
* **Stability**: another random start, b ± 0.2 and a tenth of the energies left out; the classes matched to the first
  run by the best assignment.
* Checked on an ILLUSTRATIVE plug made with this model: the five classes (pores, quartz, calcite, dolomite, pyrite)
  found with every method, more than 99 % of the pixels right, calcite's Zeff and density within 3 %.

## From a script

```python
scan = prj.volume("multi-energy")
lab, res = scan.spectral_scan((40, 160), n=5, soi="scan region", standards=rf.spectral.STANDARDS)
[(c.name, c.mineral, c.density, c.zeff) for c in res.classes]
lab.name_after_minerals()
st = rf.spectral.stability(scan.array(), np.linspace(40, 160, scan.shape[0]), 5)
seg, report = prj.volume("80 kV").dual_energy("140 kV", roi="region", references="auto", method="cluster", n=5)
seg.spectral_properties("properties.csv")
```

## Limits and common problems

* **Zeff and density are estimates**: the effective energy of a real beam depends on the material (beam hardening),
  so the density may be a few percent off and the Zeff of a class with a large spread is noisy (see its spread in the
  table).
* The pores get a density but no Zeff: their photoelectric part is too small to measure.
* Grains of a few voxels (pyrite specks) get no class of their own in the 3D segmentation by the scan's classes.
* A correlation below about 0.4 means the scan's slice is probably not in the volumes: use *Cluster the 3D volumes*.
* The standards found automatically are a guess: check the report and the segments on the image.

## Coverage

GV32 (spectral profile) — the function of GeoSlicer 2.10.0.
