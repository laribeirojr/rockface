# RockFace Tempo: migration, accumulations and the petroleum's phases

## What it is for

A source rock that expels oil and gas is the start of a petroleum system, not the end. Where did the petroleum go?
Which structures filled, which spilled, which leaked out of the area? Is a trap oil, gas, or oil with a gas cap, and
what would come out at the surface — how light an oil, how much gas per cubic metre? The **Migration** tab answers
these questions on a section or a 3D model, through time, or on a single depth map for a quick look. It gives you:

* the **petroleum as components**: the kinetics' oil and gas split into methane to hexane and heavier groups, each
  with its published constants, and your own heavy fractions characterised from a molar mass and a specific gravity;
* **flash calculations** with an equation of state: the phases (oil, gas, or both) at the conditions of each trap and
  at the surface, with the API gravity, the gas–oil ratio (GOR), the condensate–gas ratio, the densities, the
  viscosities and the formation volume factors;
* the **phase envelope** of each accumulation, with the trap's conditions on it;
* the **probability that a trap holds gas** rather than oil, given the uncertainty of the charge's gas and of the
  temperature;
* **flow paths and drainage areas** on the top of a carrier bed, the **traps** of its structure, their **fill and
  spill** (gas stays, oil spills) and the traps that join when both are full;
* **migration through time**: at each migration step the structure of that age and the charge expelled since the
  last step; the accumulations carried from one step to the next;
* **single-map migration**: any depth map of the project with a charge, for quick assessments;
* maps of the drainage areas and accumulations, the accumulations along a section, and a table of the accumulations
  (CSV).

## Before you start

* For a model: a **section** or a **3D model** (*RockFace Tempo: the 2D model on a section*, *RockFace Tempo: the 3D
  model from maps*) whose 1D settings include a **source rock** (*RockFace Tempo: generation and expulsion*), and a
  **carrier**: a layer whose top the petroleum follows — by default the first layer whose role is reservoir.
* For a single map: a **depth map** of the carrier's top (TVDSS, m) in the project (*RockFace Tempo: the earth model,
  wells and stratigraphy*). **Make the ILLUSTRATIVE structure map** writes an invented one with three domes.
* The **composition** of what the kinetics generate. The default split — gas: C1 60 %, C2 15 %, C3 12 %, iC4 3 %,
  nC4 5 %, nC5 5 %; oil: nC6 5 %, C7–C14 45 %, C15+ 50 % (mass) — is an assumption to start from, not data: replace
  it with the composition of your basin's fluids.

## Step by step

1. **Migration** tab: **Model or map** — a section, a 3D model, or *A single depth map*.
2. For a model: the **carrier**, **net-to-gross**, **irreducible water saturation**, the **porosity** (the model's
   own porosity at the carrier's top, or **fixed**), the **node spacing** of the carrier's top (*the surface's*, or a
   distance), the number of **migration steps** and, for a section, its **width** (its volumes are those of a strip
   that wide).
3. For a single map: the **depth map**, the **charge** (kg/m²) and its **oil fraction**, the carrier's
   **thickness** and **porosity**, the **sea-floor temperature**, the **temperature gradient** and the **water depth**.
4. **Composition of the generated gas and oil**: one row per component with its share of the gas and of the oil (mass
   %). **Your pseudo-components**: a name, a molar mass and a specific gravity; they then appear among the
   components.
5. **Oil or gas**: the uncertainty of the charge's gas (a log-normal σ), of the temperature (°C) and the number of
   samples for the probability of gas.
6. **Save and compute**. A model runs its section or 3D history first (some seconds per column), then the
   migration. The summary lists the accumulations — position, phase, column, oil and gas at the surface, API gravity,
   GOR and the probability of gas — the mass expelled into the carrier, held in traps and lost out of the model, and
   the warnings.
7. In the two panes: the **map** of the drainage areas (pale colours), the flow paths, the accumulations (oil green,
   gas red, numbered from the largest) and the spill paths; the **section** of the carrier with its accumulations;
   or the **phase envelope** of an accumulation (choose its number). Move the **age** slider through the migration
   steps; **Save the plot…** writes PDF, DXF, SVG or PNG. **Export the accumulations (CSV)…** writes the table.

## How it works

* **Components.** Methane to n-hexane carry the critical temperature and pressure, acentric factor and molar mass of
  the DIPPR compilation (as tabulated by Smith, Van Ness & Abbott) and the liquid specific gravities of the GPA table.
  A heavier group is characterised from its molar mass M and specific gravity γ: its normal boiling point by Riazi &
  Daubert (1980), M = 4.5673·10⁻⁵·Tb^2.1962·γ^−1.0164 (Tb in °R), then its critical temperature and pressure and
  acentric factor by Kesler & Lee (1976). The built-in C7–C14 is the single carbon number group C10 of Katz &
  Firoozabadi (1978); the C15+ has M = 340 and the γ of Søreide (1989).
* **Equation of state.** Peng & Robinson (1976), with the κ(ω) of 1978 for heavy components, van der Waals mixing and
  binary interaction coefficients (zero unless you give them). The stability of a mixture is tested by Michelsen's
  (1982) tangent-plane distance from a vapour-like and a liquid-like trial phase started from Wilson's K-values; an
  unstable mixture is split by successive substitution with the Rachford–Rice equation. A single phase is liquid
  below the pseudo-critical temperature of Li (1971) and gas above it. Densities carry Péneloux's volume translation
  (1982), fitted to each component's specific gravity, which does not change the phases. Water is a third phase that
  takes no hydrocarbon.
* **At the surface.** Each phase is flashed to the stock tank (101.325 kPa, 15.56 °C, one stage): the oil's volume
  from its components' gravities mixed ideally, its API gravity 141.5/γ − 131.5, the gas as an ideal gas; hence GOR,
  condensate–gas ratio and the formation volume factors. Viscosities: oil by Beggs & Robinson (1975), gas by Lee,
  Gonzalez & Eakin (1966).
* **Probability of gas.** Monte Carlo over the charge's light components (scaled log-normally) and the temperature
  (normal): the share of flashes in which the gas takes more volume than the oil in the trap.
* **Flow paths.** The carrier's top is a set of nodes — a grid over a 3D model (its depth surface tied to the wells,
  moved through time by the columns' burial) or points along a section. From each node the petroleum moves to the
  neighbour up the steepest rise (eight neighbours, two along a line): the flow path or ray-tracing method (Sylta 1991;
  Hantschel & Kauerauf 2009). A node higher than all its neighbours is the crest of a trap; every node belongs to the
  drainage area of the crest its path reaches. A crest on the edge of the model lets the petroleum out.
* **Charge.** What the source rocks expel between two migration steps reaches the carrier vertically above where it
  was expelled, in that step. What was expelled before the carrier was deposited is counted apart (a warning).
* **Fill and spill.** A trap holds, between its crest and its spill point (the shallowest way over the rim of its
  drainage area), for every node above the spill depth the column (at most the carrier's thickness) × the node's
  area × porosity × net-to-gross × (1 − irreducible water saturation). Its petroleum is flashed at the crest's
  pressure and temperature; beyond the capacity the oil spills first and the gas stays (Gussow 1954), into the trap
  beyond the spill point. Two full traps that spill into each other over the same saddle become one, which fills
  further down to its own spill point. At each migration step the traps are found again in the structure of that age,
  and each accumulation is put back at its former crest. The mass is balanced: everything charged is in the
  accumulations or left the model.
* **Single map.** The same on one depth map with a uniform or mapped charge, hydrostatic pressure and a linear
  temperature.

## What was checked

* **Characterisation**: Kesler & Lee give n-heptane 539.9 K, 26.6 bar and ω 0.339 against 540.2 K, 27.4 bar and 0.350;
  Riazi & Daubert give its boiling point within 3 %.
* **Equation of state**: the vapour pressure of propane at 300 K is 0.9988 MPa against 0.9976 MPa measured; with the
  volume translation, liquid propane, n-pentane and n-hexane at 20 °C are within 0.4 % of their densities (500, 626
  and 659 kg/m³); a methane–butane flash conserves every component and equalises the fugacities to 10⁻⁸; the cubic
  solver gives the roots of 200 random cubics.
* **The default petroleum** at 30 MPa and 100 °C is a single-phase light oil of 41 °API and GOR 181 sm³/sm³ whose Bo
  (1.55) is within 6 % of Standing's correlation; at 15 MPa it splits in oil and gas; its phase envelope puts the
  bubble line at 22–26 MPa between 80 and 300 °C. Beggs & Robinson give 1.79 mPa·s for a dead 35 °API oil at
  200 °F; Lee, Gonzalez & Eakin give methane 0.0116 mPa·s at 300 K.
* **Capacity**: a paraboloid dome holds, to the middle of its edges, π·a·R⁴/2 within 0.01 %.
* **Fill and spill**: on the ILLUSTRATIVE structure the three domes spill east to west at 2721.5, 2607.1 and
  2505.1 m, the last out of the map; with a small charge each is partly full, with a large one all three are full to
  their spill points and the rest leaves; a gas-rich charge gives the gas a higher probability; two full domes over one
  saddle become one trap filling below the saddle; the mass is balanced to 10⁻¹³.
* **Through time on the ILLUSTRATIVE section** (carrier: the reservoir sandstone, deposited at 66 Ma): one
  accumulation at T1, crest 3065 m, a 74 m column of 41 °API oil with GOR 164 sm³/sm³ and a probability of gas near
  zero; every migration step balanced.
* **On the ILLUSTRATIVE 3D model** the carrier dips 20–25 m/km to the north-east, more than the anticline's flank
  (about 16 m/km): there is no closure in 3D and the petroleum leaves the block at its south-west corner, while along
  the section's line the dip is only about 4 m/km and the anticline closes. A closure along a line need not be one in
  3D.

## From a script

```python
s = prj.tempo_section_example()                            # ILLUSTRATIVE
s.set_migration(cell_m=250, steps=10)
for a in s.accumulations():
    print(a["id"], a["phase"], round(a["column_m"]), round(a["api"], 1), round(a["gor"]), a["p_gas"])
s.write_plot("accumulations.pdf", kind="migration_section")
s.write_plot("envelope.pdf", kind="pvt_envelope", accumulation=1)
mr = prj.migration_single_map(prj.migration_example_map(), charge=500.0, oil_fraction=0.7)
print(mr.mass_balance())
print(prj.pvt_flash({"C1": 0.5, "nC4": 0.5}, 5.0, 60.0))
print(prj.petroleum_properties(1000.0, 200.0, 30.0, 100.0)["api"])
```

## Limits and common problems

* In the flow path method the petroleum rises vertically from the source to the carrier and moves instantly in it;
  seals between them, invasion percolation and Darcy flow through the rocks, the seal's capacity, faults and
  biodegradation are in *RockFace Tempo: migration through the rocks, seals, faults and biodegradation* (2.9.0).
* The traps are found on the nodes: a closure smaller than the node spacing is missed; choose a finer spacing.
* A crest on the edge of the model leaks; a structure that continues beyond the edge is not seen.
* The default composition is an assumption; binary interaction coefficients are zero unless given; one surface stage.
* Accumulations in a section are those of a strip of the section's width.
* The probability of gas samples only the charge's gas and the temperature (the full uncertainty comes in 2.11.0).

## Coverage

COVERAGE PMF1, PMF2, PMF3 (components, flash, surface properties, oil versus gas), PMG1, PMG2 and PMG9 (flow path
migration with drainage areas, accumulations, single-map migration) — RockFace Tempo 2.8.0.
