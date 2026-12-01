# RockFace Tempo: migration through the rocks, seals, faults and biodegradation

## What it is for

The flow path on a carrier (*RockFace Tempo: migration, accumulations and the petroleum's phases*) answers where the
petroleum goes once it is in the carrier. This page is about everything around it: how the petroleum gets from the
source rock through the rocks above it, how high a column a seal can hold before the petroleum breaks through it,
which faults stop the flow and which let it pass, what bacteria do to the oil of a cool reservoir, and where every
kilogram that was expelled ended up. The **Migration** tab gives you, on a section or a 3D model:

* four **methods**: the flow path on the carrier, **invasion percolation** through every cell, **Darcy flow**
  through every cell, and the **hybrid** of the two (percolation in the permeable rocks, Darcy in the tight ones);
* the **capillary entry pressure** of every rock from its permeability, and the **column height** each seal holds —
  above it the petroleum leaks through the seal (the gas first);
* **faults** drawn as traces in the project, each open, closed or sealing by the clay dragged into it (the **shale
  gouge ratio**), with the entry pressure that follows;
* **biodegradation** of the accumulations colder than 80 °C, component by component, so their API gravity falls, and
  the sterilisation of reservoirs that were once hotter;
* **source rock tracking**: how much of each accumulation came from each source rock;
* the **mass balance** by component and by source: charged, in the accumulations, retained along the paths, out of
  the model, leaked through the seal, biodegraded;
* a picture of the **cells' petroleum saturation** along a section (or the petroleum column of each column of a 3D
  model) and the **mass balance** as bars, and both as CSV.

## Before you start

* A **section** or a **3D model** with a source rock, as for the flow path. **Make the ILLUSTRATIVE section with a salt
  window** writes an invented one: the ILLUSTRATIVE section T2–T1–T5 with the salt replaced by sandstone between 6 and
  10 km — a window through which the source rock under the salt charges the sandstone above — and an ILLUSTRATIVE
  fault east of T1, sealing by its shale gouge, with a throw of 150 m.
* For faults: their **traces** in the project (objects of kind fault, lines in map view, drawn or imported in
  *RockFace Tempo: the earth model, wells and stratigraphy*).
* The pressure model's permeabilities (*RockFace Tempo: pressure, porosity and permeability*): the entry pressures,
  the column heights and the Darcy flow come from them.

## Step by step

1. **Migration** tab, **Model or map**: the section or the 3D model.
2. **Method**: *flow path on the carrier* (the default), *invasion percolation*, *Darcy flow* or *hybrid*.
3. **Seal of the carrier**: by default the layer above it; its **entry pressure** *from its permeability*, or a value
   in MPa. **Carrier from (hybrid)**: the permeability above which a rock is a carrier in the hybrid method (0.1 mD by
   default).
4. **Biodegradation**: on or off, the temperature above which it stops (80 °C) and the **flux** at 40 °C and below
   (10⁻⁴ kg per m² of oil–water contact per year by default).
5. **Faults**: **+** adds a row; choose the trace, its property (*open*, *closed*, *shale gouge*), its throw (m) and,
   if you know it, its shale gouge ratio (%); left blank, the ratio comes from the layers over the throw.
6. **Save and compute**. The summary adds, for each accumulation, what limits its column (spill point, seal, sealing
   fault, or not full), its biodegradation (active, sterilised, too hot, off, not a reservoir) and how much came from
   each source rock; and the masses retained along the paths, leaked through the seal and biodegraded.
7. In the panes: **Cells: petroleum saturation** (for the percolation, Darcy and hybrid methods) and **Mass balance
   by component and source**, beside the map, the section and the phase envelope. **Export the mass balance (CSV)…**
   writes the table by component.

## How it works

* **Entry pressure of a rock.** The capillary pressure the petroleum needs to enter a water-wet rock, from its
  permeability k (mD): Pe = 9·k^−0.5 psi for k above 0.00033 mD and 100·k^−0.2 psi below — the correlation of Djaouti,
  Egermann & Hennebelle (2013), which follows Thomas, Katz & Tek (1968) in tight rocks. It was measured with gas and
  water in the laboratory (taken as 0.072 N/m) and is scaled to the reservoir by the interfacial tension of the
  petroleum and water: 0.025 N/m for oil and 0.050 N/m for gas by default, mixed by the gas's share of the volume
  (Schowalter 1979). In the cells the saturation follows Brooks & Corey (1964), Pc = Pe·Sw*^(−1/λ) with λ 2, and the
  petroleum's relative permeability (S/(1 − Swi))².
* **Column heights and seal breakthrough (flow path).** A seal of entry pressure Pe holds a column of
  Pe/((ρw − ρ)·g) under a trap's crest, ρ the mean density of its petroleum. When that height comes before the spill
  point, the trap is limited by its seal: the petroleum in contact with the seal — the gas cap first — leaks through
  it and the oil stays; when the spill point comes first, the oil spills and the gas stays (Sales 1997). The seal's
  permeability is that of its tightest cell in the column at that time.
* **Faults.** At a point of a fault the **shale gouge ratio** is the clay fraction of the rocks that slipped past it:
  the clay volume fraction of each layer times its thickness within a window as high as the throw, over the throw
  (Yielding, Needham & Freeman 1997). The model has the trace and a throw, not the fault's plane, so the window is
  centred on the depth of the point and read in the columns on both sides. The fault rock's entry pressure is
  FZP = 10^(SGR/27 − C) bar, C 0.5 above 3.0 km of burial, 0.25 to 3.5 km and 0 deeper (Bretan, Yielding & Jones
  2003). A link that crosses a closed fault is cut; across a sealing fault the petroleum passes only when its buoyancy
  pressure there exceeds FZP — on the carrier's top the flow paths stop at the fault, a fault-bounded closure is a
  trap, and it spills across the fault at the saddle's depth plus the column FZP holds.
* **Invasion percolation.** The cells of the columns are linked one above the other and side by side with the cells
  of the same layer in the neighbouring columns. The petroleum of a connected cluster is at rest: its capillary
  pressure at depth z is C − Δρ·g·z, so the next cell it enters is the one with the lowest Pe + Δρ·g·z (Wilkinson 1984;
  Carruthers 2003): shallow and coarse cells first. Every cell of a cluster holds the saturation of its capillary
  pressure (at least a residual 0.02, what a path keeps), so a cluster under a seal fills from the top down. C rises
  until the cluster holds its petroleum. What passes a spill point, breaks through a seal or crosses a fault goes on
  as a cluster of its own; what reaches the sediment surface or a carrier at the model's side leaves the model.
* **Darcy flow.** Between two cells F = T·kr(S)/μ·(Δρ·g·Δz + ΔPc + Δu): T the transmissibility k·A/d, μ the
  petroleum's viscosity, Δu the difference of the water's overpressure, a fault's entry pressure taken off. Each
  migration step is solved implicitly (Newton's method on the saturations, its time step cut where it does not
  converge) and the composition moves with the volume. Expelled petroleum that a tight cell cannot hold rises into
  the cells above it.
* **Hybrid.** Percolation in the cells above *carrier from* (0.1 mD), Darcy in the others: what Darcy brings into a
  carrier joins its percolation in the same step; a cluster that reaches a tight cell holds at that cell's entry
  pressure and its excess enters the cell, where Darcy moves it.
* **Where the charge enters.** In the cell methods each source rock's expulsion enters the cell above it if that cell
  is a carrier, otherwise the source rock's top cell; it counts from the first expulsion, before or after the carrier
  was deposited.
* **Accumulations of the cells**: connected cells with a petroleum saturation of 0.1 or more; their petroleum is
  flashed at the crest's pressure and temperature, as on the carrier.
* **Biodegradation.** An accumulation colder than 80 °C loses petroleum at its oil–water contact (its area): at
  10⁻⁴ kg/m²/year at 40 °C and below, nothing at 80 °C and in between in proportion — the fluxes of 10⁻⁴ to 10⁻³
  kg/m²/year and the temperature control of Larter et al. (2006). A reservoir once at 80 °C is sterilised and never
  degrades again (Wilhelms et al. 2001). The loss takes the components by their susceptibility — propane and n-butane
  first, then n-pentane, n-hexane, i-butane, the C7–C14 group and ethane, little of the C15+ and none of the methane
  (James & Burns 1984; Wenger et al. 2002).
* **Tracking and balance.** Every mole carries the source rock that expelled it; spills, leaks, mixing and
  degradation move all sources alike. The balance by component and source closes at every step.

## What was checked

* **Entry pressures**: Djaouti's two laws meet at 0.00033 mD (about 495 psi); an oil's entry pressure is 1.51 MPa in
  a shale of 10⁻⁴ mD, 6.0 MPa in halite (10⁻⁷ mD) and 0.1 kPa in the ILLUSTRATIVE sandstone. Bretan's envelope gives
  10^0.5 bar at SGR 27 % above 3 km. A window of 100 m over 40 m of shale (clay 0.6) has an SGR of 24 %.
* **Seal capacity**: a dome closing 400 m under a seal of 0.3 MPa holds the column Pe/(Δρ·g) within 2 %; the excess
  leaks, richer in methane than what stays; without the seal the column is larger and nothing leaks.
* **Faults**: on a monocline cut by a sealing fault the flow paths stop at the fault, the fault-bounded block becomes
  a trap and spills across the fault, below the saddle; a closed fault lets nothing across.
* **Biodegradation**: the mass removed is the flux × the temperature factor × the area × the time, exactly; methane
  is spared, propane goes faster than the C15+, the API gravity falls; above 80 °C, or switched off, nothing is lost.
* **The ILLUSTRATIVE section with a salt window** (10 steps):
  * flow path — two accumulations: at T1 (crest 3065 m, 23.5 Mt of 38 °API oil, biodegraded at 62 °C) and east of
    the fault (crest 3185 m, 14.8 Mt); 18.3 Mt biodegraded, 29.8 Mt out of the model;
  * hybrid — the sandstone holds the T1 accumulation (crest 3065 m, a 64 m column, 37.9 Mt) and a small one east of
    the fault; 274 Mt stay in the source rock under the salt, where Darcy flow is slow;
  * Darcy — the same two accumulations in the sandstone (23.4 and 17.2 Mt);
  * invasion percolation — the source rock, treated only by its entry pressure, carries the oil up-dip inside itself
    under the salt (373 Mt there); none reaches the sandstone through the window;
  * every method balances its mass to 10⁻¹⁵ at every step.
* **The ILLUSTRATIVE 3D model** (continuous salt): the hybrid method keeps all the petroleum under the salt.

## From a script

```python
s = prj.migration_example_model()                          # ILLUSTRATIVE, with the salt window and the fault
for method in ("flowpath", "hybrid", "darcy"):
    s.set_migration(method=method, steps=8)
    print(method, {k: round(v / 1e9, 2) for k, v in s.mass_balance().items() if k != "error"})
    for a in s.accumulations():
        print("  ", a["id"], a.get("layer", ""), round(a["crest_m"]), round(a["column_m"]), a["limit"], a["bio"])
s.set_fault("ILLUSTRATIVE fault (migration)", mode="closed")
s.write_plot("cells.pdf", kind="migration_cells")
s.write_plot("balance.pdf", kind="migration_balance")
print(s.mass_balance(by="component"))
print(prj.entry_pressure(1e-4), prj.fault_entry_pressure(30.0, 2500.0))
```

## Limits and common problems

* The cells are those of the model: percolation at that resolution fills a carrier cell along its path, and a thin
  seal or a small closure inside a cell is not seen; refine the cells (``cell_m`` of the history) for detail.
* Invasion percolation knows no time: a tight source rock with a uniform entry pressure behaves as a carrier. The
  hybrid method lets Darcy flow keep the petroleum in tight rocks for as long as it really takes.
* The petroleum moves as one phase in the cells (its density and interfacial tension from the step's flash); the
  flow path separates oil and gas in its traps.
* One density and one viscosity per step for all the petroleum of the cells; the seal's capacity uses the trap's mean
  density.
* Faults have a trace and a throw, not a plane; the shale gouge window is centred on the point. Fault permeability is
  that of the rocks on both sides (only the entry pressure is the fault's).
* Biodegradation's flux, its temperature shape and the components' susceptibilities are assumptions from the
  literature; methanogenesis and water washing are not modelled.
* The model's sides are open to carriers only; a structure that continues beyond them is not seen.

## Coverage

COVERAGE PMG3 (invasion percolation), PMG4 (Darcy flow), PMG5 (hybrid), PMG6 (faults in migration), PMG7 (column
heights and seal breakthrough), PMG8 (biodegradation by component), PME7 (source rock tracking) and the fault
properties of PMA7 — RockFace Tempo 2.9.0.
