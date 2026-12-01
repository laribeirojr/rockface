# RockFace Tempo: geomechanics, gas hydrates and CO₂ storage

## What it is for

A basin model already knows the burial, the porosity, the vertical stress and the pore pressure of every rock through
time. The **Special modules** tab turns them into three answers:

* **Geomechanics** — the elastic properties of every cell (Young's modulus, Poisson's ratio, Biot's coefficient,
  Vp, Vs and impedance), its strength (unconfined compressive strength and friction angle), the horizontal stresses
  with tectonic strains fitted to leak-off tests, where the rock fails in shear or in tension, its compaction strain,
  and the **mud-weight window** of a vertical well at the model's place; the pore pressure from a sonic or
  resistivity log by Eaton's method from a script.
* **Gas hydrates** — the zone below the sea floor where methane hydrate is stable, at every time step of a 1D model, a
  section or a 3D model.
* **CO₂ storage** — the phase diagram of CO₂ and its density with depth, the storage resource of a saline formation,
  and CO₂ injected at a point of a depth map that rises, fills the traps and spills.

## Before you start

* A **1D model** with its pressure history (*RockFace Tempo: pressure and compaction*): the stresses come
  from it. **ILLUSTRATIVE basin** in the toolbar writes an invented one.
* For the hydrates, a model under the sea (its water depth from the burial history's paleo water depth); a section or
  a 3D model gives the zone at each of its columns.
* For the CO₂ injection, a **depth map** of the top of the storage formation in the project (the ILLUSTRATIVE
  structure of *RockFace Tempo: migration, accumulations and the petroleum's phases* will do).

## Step by step

1. **Special modules** tab, **Model**: the 1D model (a section or a 3D model for the hydrates).
2. **Geomechanics**: the tectonic strains εh and εH (‰, compression positive; 0 for a relaxed basin), the height of
   the rotary table above the sea, Biot's coefficient in the stresses (*1*, the usual choice, or *from the rock
   physics*). Type leak-off tests in **Measured minimum stresses** (TVDSS, MPa) and press **Fit the tectonic strains
   to the measured stresses**, or press **Compute the stresses and the mud-weight window**. The panes show the
   stresses and the failure index, the **mud-weight window** (pore pressure, wall collapse, minimum stress, breakdown,
   the safe window shaded) and the elastic properties against depth; the summary gives each layer's mean values.
3. **Hydrates**: the pore water (*sea water* or *fresh water*) and whether to add the overpressure; **Compute the
   hydrate stability zone through time**. The panes show the thickness of the zone through time (along the section
   for a section) and today's temperature beside the dissociation temperature.
4. **CO₂ storage**: the water depth, the sea-floor temperature, the gradient and a depth; **CO₂ phase and density
   with depth** draws the phase diagram with the column's path and the density. For the **Storage resource**, the
   area, gross thickness, porosity, depth and lithology of the formation (and your own efficiency if you have one).
   For an **injection**, the depth map, the point, the mass in Mt and the seal's entry pressure; **Inject and let the
   CO₂ migrate** lists the traps it fills, their phase and density, and draws the map.
5. **Export the table (CSV)…** writes the last result: the column of stresses and mud weights, the zone through
   time, the density profile.

## How it works

* **Elastic properties.** Each lithology is a mineral or a mixture of minerals: quartz (K 36.8 GPa, G 44.0 GPa) for
  sandstone, calcite (76.8 and 32.0) for chalk, an effective shale mineral (25.0 and 12.0) for shale, halite (24.8 and
  14.9), a granite (53 and 33, a round value) for the basement; mixtures by Hill's average (Mavko, Mukerji & Dvorkin,
  *The Rock Physics Handbook*). The dry frame softens linearly with porosity to nothing at the critical porosity φc
  (Nur et al. 1998: 0.40 for sandstone, 0.60 for chalk, 0.05 for crystalline rock; a shale takes its depositional
  porosity), so K_dry = Km·(1 − φ/φc) and G_dry likewise; Biot's coefficient is 1 − K_dry/Km; the rock full of water
  follows Gassmann (1951). Hence E, ν, Vp, Vs and the impedance.
* **Stresses.** Sv and the pore pressure come from the pressure history. The horizontal stresses follow the
  poroelastic model of a laterally confined layer with tectonic strains (Thiercelin & Plumb 1994):
  Shmin = ν/(1 − ν)·(Sv − α·Pp) + α·Pp + E/(1 − ν²)·(εh + ν·εH), and SHmax with the strains swapped; α = 1 by default
  (the form of Eaton 1969). Salt creeps: in halite the stress is Sv in every direction. Shmin is linear in the
  strains, so the fit to leak-off tests is exact in one step.
* **Strength and failure.** UCS from porosity by Chang, Zoback & Khaksar (2006): sandstone 277·exp(−10φ) MPa, shale
  2.922·φ^−0.96, chalk 135.9·exp(−4.8φ); halite 25 MPa and basement 150 MPa are round values. Friction angle 57.8 −
  105φ degrees for sandstone, 31° (μ = 0.6, Byerlee 1978) for the others; tensile strength UCS/10. The failure index
  is (σ1 − q·σ3)/UCS, in effective stresses, with q = (1 + sin φf)/(1 − sin φf): 1 or more is shear failure; Pp above Shmin plus the
  tensile strength is fracturing in tension.
* **Mud-weight window** of a vertical well: the lower limit is the larger of the pore pressure and the pressure that
  keeps the wall from failing in shear, (3·SHmax − Shmin − UCS + (q − 1)·Pp)/(1 + q) (Kirsch's stresses at the wall
  and Mohr–Coulomb; Zoback, *Reservoir Geomechanics*, 2007); the upper limit is the minimum stress (losses), with the
  breakdown pressure 3·Shmin − SHmax − Pp + T0 beside it. Mud weights are pressures over the depth below the rotary
  table.
* **Strain**: the compaction strain of every cell since its deposition, 1 − (1 − φ0)/(1 − φ).
* **Pore pressure from logs** (Eaton 1975): Pp = Sv − (Sv − Ph)·(Δtn/Δt)³ for the sonic, (R/Rn)^1.2 for the
  resistivity, the normal trend an exponential fitted over an interval you choose as normally pressured.
* **Hydrate stability.** Methane hydrate in sea water dissociates at 1/T = 3.79·10⁻³ − 2.83·10⁻⁴·log10 P (T in K, P
  in MPa; Dickens & Quinby-Hunt 1994, measured between 2.5 and 10 MPa), about 1.1 K warmer in fresh water. At each
  time step the column's temperature (the thermal history) is compared with that curve at the column's pressure
  (hydrostatic plus the atmosphere, or the pore pressure with its overpressure): the zone runs from the sea floor
  down to where the temperature reaches the curve. A warning says when the base lies beyond the measured 10 MPa.
* **CO₂.** The phase diagram uses the auxiliary equations of Span & Wagner (1996): triple point 216.592 K and
  0.51795 MPa, critical point 304.1282 K and 7.3773 MPa, the vapour-pressure, sublimation and melting curves. The
  density comes from the Peng–Robinson equation of the PVT module with CO₂ as a component and a volume translation
  fitted by RockFace to Span & Wagner's tabulated densities.
* **Storage resource** by the US-DOE volumetric method (Goodman et al. 2011): G = A·h·φ·ρ·E with the efficiency E of
  their Monte Carlo study — clastics 0.51 % (P10) to 5.4 % (P90), dolomite 0.64 to 5.5 %, limestone 0.40 to 4.1 %.
* **Injection**: the CO₂ is a buoyant component on the depth map, moved as petroleum is in single-map migration
  (flow paths, traps that fill and spill, a seal of given entry pressure), its phase and density at each trap's crest.

## What was checked

* **Rock physics**: the brine-filled sandstone's Vp at porosities 0.10, 0.20 and 0.25 within 6 % of Han's (1986)
  clean sandstones at 40 MPa (4.65 km/s against 4.47 at 0.20); halite at 4.55 km/s; with no pores Gassmann returns
  the mineral; Biot's coefficient equals φ/φc.
* **Strength and failure**: Chang's laws reproduced; at the wall of a well under isotropic stress the collapse
  pressure satisfies Kirsch and Mohr–Coulomb exactly; the breakdown pressure is 3·Shmin − SHmax − Pp + T0.
* **Stresses**: with no tectonic strain Shmin − Pp = ν/(1 − ν)·(Sv − Pp) in every rock and Shmin = Sv in the salt;
  a leak-off test 4 MPa above the relaxed stress is fitted exactly by the strains; the window's lower limit never
  falls below the pore pressure.
* **Eaton**: a sonic made from a known pore pressure (overpressured below 2500 m) gives it back to 10⁻⁶ MPa.
* **Hydrates**: the curve matches Dickens & Quinby-Hunt's sea-water measurements (2.76 MPa, 272.4 K; 3.45 MPa,
  275.0 K) within 0.5 K. A margin like the Blake Ridge (2770 m of water, 3 °C, 40 °C/km) has its base at 541 m below
  the sea floor, where the geotherm meets the curve; with a sea floor 20 °C warmer there is no zone. The ILLUSTRATIVE
  basin (1800 m of water, 4 °C at the sea floor) has a zone 262 m thick today, 252–277 m along its section.
* **CO₂**: vapour pressure at 0 °C 3.485 MPa (Span & Wagner's table: 3.4851); dry ice sublimates at 1 atm near
  −78.5 °C; against Span & Wagner's table 35 at 10 and 20 MPa from 300 to 400 K the density is within 3 % in the
  root mean square and 7 % at worst (at 10 MPa and 310 K, beside the critical point). 5 Mt injected into the
  ILLUSTRATIVE structure fill one trap (crest 2547 m, 7 km²) as a supercritical fluid of about 700 kg/m³, the mass
  balanced to 10⁻¹⁵. A formation of 100 km², 50 m and 20 % porosity holds 3.6 to 37.8 Mt at 700 kg/m³.

## From a script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
g = m.geomech()
for r in g.layers():
    print(r["layer"], round(r["e"], 1), round(r["nu"], 2), round(r["ucs"]), round(r["failure"], 2))
w = m.mud_window()
print(w["z"][:5], w["emw_pp"][:5], w["emw_upper"][:5])
m.set_geomech(calibration=[[3500.0, 45.0]])
print(m.calibrate_geomech())
m.write_geomech_csv("stresses.csv")
m.special_plot(g, "window.pdf", "geomech_window")
hz = m.hydrate_zone()
print(hz.thickness[0, -1], hz.base[0, -1])
print(prj.co2_phase(40, 10), prj.co2_density(50, 20))
print(prj.co2_capacity(100, 50, 0.2, 700))
mr, summary = prj.co2_inject(prj.migration_example_map(), [(20000, 20000, 5.0)])
print(summary)
```

## Limits and common problems

* The elastic properties are those of a dry frame by Nur's critical porosity, an upper bound of stiffness: clean
  sandstones get a low Poisson's ratio (about 0.07), so their uniaxial-strain stress is close to the pore pressure.
  Give Poisson's ratio of a lithology (``set_geomech(poisson={...})``) or fit the tectonic strains to measured stresses.
* Stresses are vertical and horizontal (a vertical principal stress); the window is that of a vertical well, with no
  orientation of the horizontal stresses and no chemistry of shales.
* The strength laws are global correlations; local calibration with core tests is always better.
* The hydrate curve is that of methane in sea water; other gases, salinities changed by the hydrate's formation and
  the supply of methane are not modelled — the zone is where hydrate can exist.
* The CO₂ density is an equation of state, not the reference equation; dissolution in brine, residual trapping and
  mineralisation are not modelled in the injection.

## Coverage

COVERAGE PMB5 (elastic properties for geomechanics), PMH5 (geomechanics: stress and strain, rock failure, pore
pressure, mud weight), PMH4 (gas hydrate stability through time) and PMH6 (CO₂ storage: component injection, phase
diagram) — RockFace Tempo 2.10.0.
