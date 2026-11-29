# RockFace Terra: the 3-D model with uncertainty

## What it is for

The geological model (*RockFace Terra: terrain, 3-D model and earthworks*) gives one answer: one set of surfaces
through the holes. Between the holes nobody knows the ground that well, and this page says how well. Terra makes many
equally likely models, all of them honouring the holes, and from them:

* the **probability** of each unit at every point, the **most probable unit** and how sure it is;
* the **P10, P50 and P90** of every contact, of every unit's volume and of the cut of every unit in the earthworks;
* probability **maps** at a depth, probability **sections** along a line, a **virtual hole** with the probability of
  each unit with depth;
* the probability volume for 3-D viewers (**VTK**) and the **P10, P50 and P90 models** as DXF, IFC, LandXML or OBJ.

P10 is the value with one chance in ten of being smaller, P90 the value with one chance in ten of being larger.

## Before you start

* A geological model that can be built (**3-D model → Geological model → Build the model**): holes with layers and
  units, the terrain, the faults if there are any. The simulation uses the same settings (terrain-following or
  horizontal layers, edges, bottom, faults, erosion, landslides).
* Or a **log section** (*RockFace Terra: log sections*): its lithology, zones, named tops or the explained
  correlation become the units. Each contact is placed at its true position: a deviated hole puts its contacts along
  its path, not under its collar.
* The more holes, the better the variograms: with fewer than twelve holes a unit gets a default variogram (the range
  half the site's size).

## Step by step

1. **3-D model → Uncertainty**.
2. Choose the **Method**:
   * **Surfaces (Gaussian)**, the default for layered ground: each unit's thickness (or each contact's elevation,
     when the model's layers are horizontal) varies between the holes as a random field; the order of the units is
     kept in every model.
   * **Indicators (SIS)**: ground without a clear order of units, such as fills or mixed soils.
   * **Multiple-point (MPS)**: the units copied from the patterns of a training image, here the deterministic model.
3. Choose the **Data**: the holes' layers, or one of the site's log sections.
4. **Realizations** (40 is a good start; more give smoother probabilities), **Seed** (the same seed gives the same
   models), **Error of the contacts** (how far a logged contact may be from the true one, 5 cm by default),
   **Trend** (automatic, constant or a plane) and, for the voxel methods, the **Voxel height**.
5. **Simulate**. The upper table lists the variables: how many holes give a value, how many say "at most" (the unit is
   absent) or "at least" (the hole ended inside it), the trend and the fitted variogram — model, range, sill, nugget
   and, when the data show one, the direction and ratio of the anisotropy. The second table gives the P10, P50 and P90
   of every unit's volume beside the deterministic model's.
6. **Map**: the most probable unit at a depth below the ground (paler where less sure), the probability of one unit,
   or how uncertain the top of a unit is (P90 − P10, in metres).
7. **Probability section**: a line in the site's coordinates (x y; x y …). Each cell takes the colour of its most
   probable unit, paler where less sure; the P50 of every contact is a line between its P10 and P90 dashed. Choose
   *The probability of a unit* in the map list to draw that unit alone.
8. **Virtual hole**: x and y; the table lists, every half metre, the probability of each unit.
9. **Earthworks P10/P50/P90**: the stages of the *Earthworks* tab; the cut of every unit in every stage. The total
   cut and fill do not change between the models (the terrain is known), only how much of each unit is dug.
10. Files: **Save the sheet…** (PDF, DXF, SVG, PNG), **Probability volume (VTK)…**, **Model…** (P10, P50 or P90 as
    IFC, DXF, LandXML or OBJ) and **Table (CSV)…**.

**The potentiometric map by kriging**: in **Wells → Potentiometric map**, choose **Kriging** as the interpolation;
**Show → The error map** draws the kriging standard deviation instead of the heads. The legend gives the variogram,
the trend and the cross-validation.

**Log sections**: **Propose (correlation)…** runs the explained correlation on the section's holes and shows each
layer's unit and confidence; **Connect by these units** connects the section by them, the less sure links dashed
and labelled. The section's units can then feed the 3-D model.

## How it works

* **Surfaces**: each variable is a Gaussian random field with a variogram fitted to the holes by weighted least
  squares (Cressie 1985), with the anisotropy chosen by leave-one-out cross-validation. Unconditional fields are made
  by the spectral method on a circulant embedding of the covariance (Dietrich & Newsam 1997) and conditioned to the
  holes by kriging the residuals (Journel & Huijbregts 1978). A thickness is the positive part of its field, so a unit
  absent in a hole is a datum "field ≤ 0" and a hole that ended inside a unit says "at least what was drilled"; such
  bounds are drawn by Gibbs sampling of the truncated Gaussian (Freulon & de Fouquet 1993), and the trend and the
  variogram are fitted again with them. Each model honours the holes to within the error of the contacts.
* **Indicators**: sequential indicator simulation (Journel & Alabert 1989; Deutsch & Journel 1998) on a voxel grid
  that follows the terrain, simple kriging around the proportion of each unit at each depth in the holes (the
  vertical proportion curve), one variogram whose vertical range is fitted along the holes and horizontal range
  between them.
* **MPS**: direct sampling (Mariethoz, Renard & Straubhaar 2010), the method of RockFace MC's image generation, with
  the deterministic model as the training image and the holes kept.
* The voxel methods visit the grid coarse first (Tran 1994) and in small batches drawn together, so a model of a few
  hundred thousand voxels takes seconds.
* **Kriging the heads**: ordinary kriging or kriging with a linear drift (Matheron 1969), chosen by an F test; the
  sill scaled so that the leave-one-out errors match the kriging variance.
* **Explained correlation** for log sections: the sequence alignment of 1.14.0 (*RockFace Terra: explained
  correlation*).

## What was checked

On the ILLUSTRATIVE synthetic site, whose true ground is known, at 3,000 random points:

| Check | Surfaces | Indicators | MPS | Deterministic model |
|---|---|---|---|---|
| The most probable unit is the true one | 94 % | 86 % | 88 % | 90 % |
| Brier score (0 is perfect) | 0.08 | 0.20 | 0.19 | 0.20 |
| Points said to be 70–90 % sure are right | 86 % | 74 % | 62 % | — |

* **Contacts**: the P10–P90 of the top of each unit held the truth at 88 to 95 % of the points (80 % expected); the
  P50 was 2 to 8 cm off the truth where the deterministic model was 4 to 36 cm off.
* **Volumes**: four of the five soils' true volumes fell between the P10 and the P90; the fifth, the thickest, was
  0.3 % above its P90.
* **Earthworks**: on 24 platforms cut into two synthetic sites, the P10–P90 of each unit's cut held the truth in 71 to
  74 % of the cases, and within 3 % of it in 96 %; the P50 was 7 to 11 % off the true cut, the deterministic model
  17 to 23 %.
* **Heads**: on 5 sites × 4 campaigns, kriging was as close to the true heads as the linear interpolation (RMSE
  0.18 m) and closer than the inverse distance (0.32 m); the true head was within 1.645 kriging standard deviations
  at 86 % of the points (90 % expected).
* In every model the holes are honoured: without the error of the contacts, the median miss at a hole is under 1 cm.

## From a script

```python
s = prj.terra_example()
s.set_geostat(method="surfaces", realizations=40, seed=1)
R = s.simulate_model()
for v in s.model_uncertainty(R)["volumes"]:
    print(v["unit"], round(v["p10"]), round(v["p50"]), round(v["p90"]), "model", round(v["model"]))
x, y = R.ctx["used"][0]["x"] + 40, R.ctx["used"][0]["y"] + 25
for row in s.probability_hole(x, y, dz=1.0, realizations=R)[:6]:
    print(row["depth"], row["unit"], row["p"])
e = s.earthwork_quantiles(R)
s.write_probability_vtk("probability.vtk", realizations=R)
s.export_quantile_model("model_P90.ifc", 0.9, realizations=R)
b = s.geomodel()["bounds"]
axis = [(b[0], (b[1] + b[3]) / 2), (b[2], (b[1] + b[3]) / 2)]
s.uncertainty_sheet("section.pdf", axis=axis, realizations=R)
s.uncertainty_sheet("AL.pdf", kind="plan", what="probability", unit="AL", depth=2.0, realizations=R)
pm = s.potentiometric("ILL C1 2026-01", method="kriging")
print(pm["vario"]["model"], pm["drift"], round(pm["cv"]["msse"], 2))
s.potentiometric_map("ILL C1 2026-01", "error.pdf", method="kriging", what="error")
s.new_log_section("ILLUSTRATIVE A–A'", ["SP-01", "SP-02", "SP-03", "SP-04", "SP-05"])
res = s.propose_log_connections("ILLUSTRATIVE A–A'")
s.accept_log_connections("ILLUSTRATIVE A–A'", res)
R2 = s.simulate_model(source="section:ILLUSTRATIVE A–A'", realizations=20)
```

`rf.terra_geostat` has the pieces (`fit`, `krige`, `cross_validate`, `FieldMaker`, `Realizations`), and `rf.krige`
and `rf.fit_variogram` work on any points (x, y, value).

## Limits and common problems

* The models know the ground only from the holes: a lens or a channel between holes gets some chance in every gap,
  more than a geologist who knows the deposit would give it. Read the P10–P90 as the spread the holes allow, not as a
  guarantee.
* With the deterministic model as its training image, MPS stays close to that model and is over-sure; use it to see
  the model's patterns honour the holes, and the surfaces for the uncertainty.
* The indicators blur thin layers into their neighbours; use them where the units have no clear order.
* The terrain is taken as known: its own uncertainty is not simulated.
* The voxel methods have no contacts, so they give no P10/P50/P90 models nor the spread of a contact.
* Kriging the heads needs at least three wells; with fewer than twelve the variogram is a default, scaled by the
  cross-validation.

## Coverage

Terra innovation TI5 — RockFace Terra 1.22.0.
