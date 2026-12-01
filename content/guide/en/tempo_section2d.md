# RockFace Tempo: the 2D model on a section

## What it is for

A 1D model tells the history of one point. A **section model** tells the history of a whole line across the basin:
layers that thin, pinch out or change facies, a salt pillow, an erosion that is deeper on one side, a heat flow that
changes along the line. Heat and water do not only move up and down: they also move sideways, from a hot column into
a cool one, from an overpressured shale into a draining one. The **Section (2D)** tab builds the model along a line
and runs the burial, temperature, maturity, pressure and generation of the whole section through time. It gives you:

* the **line** through wells (the depths tied to their tops) or through points, cut into **columns** at a regular
  spacing;
* the depths of the horizons from the project's **surfaces** or from **depth picks** read from a CSV file (from an
  interpretation of seismic or any other);
* **facies by region** (a layer's lithology changes along the line), an **erosion** whose thickness changes along
  the line, and **boundary conditions along the line**: the stretching factor of a rift, the heat flow and the
  paleo water depth;
* heat and overpressure **coupled between the columns** (2D), or each column on its own (multi-1D), to compare;
* the section at any age coloured by layer, lithology, temperature, vitrinite reflectance, overpressure, porosity or
  transformation ratio, and any of these values along the horizons.

## Before you start

* The horizons with their ages, the depth surfaces and the wells with their tops (*RockFace Tempo: the earth model, wells and stratigraphy*),
  and a 1D model with its lithologies, roles, events and settings (*RockFace Tempo: lithologies and the basin
  model* and the following pages): a section starts from a 1D model and takes its layers and settings.
* The **ILLUSTRATIVE basin** already has an ILLUSTRATIVE section through the wells T2, T1 and T5 (32 km, a column
  every 2 km), with invented lateral changes: the Miocene shaly sandstone turns to shale beyond 22 km, the eroded
  Oligocene shale is 450 m thick in the north-west and 150 m in the south-east, and the rift is stretched by 2.2 in
  the north-west and 1.8 in the south-east.

## Step by step

1. **Section (2D)** tab: choose the **section model**, or **New section…**: a name, the 1D model whose layers and
   settings the section takes, the **column spacing**, and the line — tick the wells in the order of the list, or
   type points as `x, y; x, y` in the project's coordinate system.
2. The line is described above the tables: its length, the number of columns, their spacing, the wells on it and the
   number of depth picks. Change the **column spacing** to sample the line again.
3. **Heat and pressure**: *coupled between the columns (2D)* or *each column on its own (multi-1D)*.
4. **Depth picks (CSV)…** reads a file with the columns `horizon`, `distance_m` and `depth_m` (TVDSS); the horizons
   with picks follow them, the others keep the surfaces. **Back to the surfaces** removes the picks.
5. **Facies by region**: a row per region — the layer, from and to (km along the line) and the lithology there.
6. **Erosion along the line**: rows of the eroded horizon, the distance (km) and the thickness eroded there (m),
   interpolated between the rows; where it is zero the erosion does not happen.
7. **Boundary conditions along the line**: rows of the condition, the distance (km) and the value — the stretching
   factor β (a number, for a rift), or a table `age: value; age: value` for the heat flow (Ma: mW/m²) or the paleo
   water depth (Ma: m). Between two rows the values are interpolated; beyond the first and the last they are held.
8. **Save and compute**. The section runs column by column (a few seconds per column); the summary gives the range of
   temperature at the top of each layer and of the transformation ratio of the source rocks along the line today, and
   the warnings with the number of columns where they apply.
9. In the two panes choose the **picture** — the section coloured by a quantity, or a quantity along the horizons —
   and move the **age** slider to see the section at any time step; **Save the plot…** writes it as PDF, DXF, SVG or
   PNG. **Export the section today (CSV)…** writes per column the depth, temperature, %Ro and overpressure of every
   horizon.

## How it works

* **The line and its columns.** The line is cut into columns equally spaced along it, each at its map position. At
  each column the depth of every horizon comes from its surface; at the wells of the line, the difference between
  the top and the surface is spread along the line by linear interpolation between the wells and held beyond the
  first and the last, so the section honours the tops. Picks of a horizon, interpolated along the line, take the place
  of its surface. A horizon above the one over it makes a layer of no thickness there (a warning).
* **Each column** is a 1D model: the layers with the column's thicknesses and lithologies, the erosions with their
  thickness there, the water depth of the column (the 1D model's table scaled so that it ends at the column's present
  water depth, or the controls along the line), its heat flow (the controls, the β along the line, or the project's
  heat-flow map read at the column). Compaction is vertical, as in 1D; all the columns share their time steps.
* **Heat in 2D.** Every time step solves, implicitly, the conduction of 2.3.0 in every column and between the cells
  of neighbouring columns. Two cells of neighbouring columns exchange heat through the part of their sides that
  overlaps in depth: per unit area of the column the conductance is the overlap × the harmonic mean of the two
  conductivities ÷ the square of the column spacing. This is the two-point flux of the finite volumes on a grid whose
  columns are not aligned in depth (Hantschel & Kauerauf 2009). The ends of the section are closed: no heat
  or water crosses them. The conductivity is the same in every direction.
* **Overpressure in 2D.** The compaction flow of 2.4.0 in every column and, in the same way, the flow between the
  overlapping cells of neighbouring columns with the hydraulic conductance k/μ. The flow sideways is driven by the
  overpressure alone, since the hydrostatic pressure depends on depth only. The solid thicknesses of all the columns
  are corrected together until the coupled run reproduces every present thickness (and every eroded thickness when its
  erosion began) to 1 m.
* **Maturity and generation** of 2.3.0 and 2.5.0 in every column, on the 2D temperatures.
* **Multi-1D.** With each column on its own, every column runs exactly as a 1D model: the quick look, and the
  reference that shows what the coupling changes.

## What was checked

* **Steady 2D conduction** against the closed form for a block heated from below by a heat flow that changes along
  it as a cosine (the top at a fixed temperature, closed sides): the lateral part of the temperature agrees within
  1·10⁻⁵ of its size.
* **Identical columns give the 1D answer**: a section whose columns are all alike has, at every column, the
  temperatures of the 1D model to 10⁻⁷ °C and its overpressure to 1 Pa.
* **The coupling spreads lateral changes**: on the ILLUSTRATIVE section the facies change of the Miocene at 22 km
  makes a step of 10.4 °C between two columns at the top of the source rock when each column runs on its own, and of
  2.5 °C when heat flows between them; the overpressure below the salt varies less along the line (28.0–29.6 MPa
  against 27.8–30.8 MPa).
* **The section**: the depths at the wells T2 and T5 equal their tops; the erosion, the facies and the stretching
  factor of each column follow the values along the line; the transformation ratio of the source rock is 42 to 54 %
  along the line today.

## From a script

```python
s = prj.tempo_section_example()                            # ILLUSTRATIVE
sh = s.section()                                           # coupled (2D)
print(sh.horizon_values("Base Salt", "temperature"))      # °C per column today
one = s.section(coupling="1d")                             # each column on its own
s.write_plot("section.pdf", kind="section_temperature", age=66)
s.write_plot("along.svg", kind="along_tr", lang="pt")
n = prj.new_section("ILLUSTRATIVE line", points=[(405000, 7615000), (435000, 7615000)], spacing_m=2000,
                    like=prj.tempo_example())
n.set_picks("picks.csv")
n.set_facies("Top Miocene", [(15000, 30000, "shale")])
n.set_lateral(heat_flow=[{"distance_m": 0, "table": [(0, 55)]}, {"distance_m": 30000, "table": [(0, 70)]}])
n.write_section_csv("section_today.csv")
```

## Limits and common problems

* A section takes a few seconds per column; a fine spacing on a long line multiplies the time.
* The columns are vertical and stay at their map positions: faults that move the rock sideways, salt that flows
  and structural restoration come with the special modules (2.10.0).
* The conductivity and the permeability are the same in every direction (no anisotropy yet), and the lateral flux
  uses the overlap of the cells, an approximation where the layers dip steeply.
* The ends of the section are closed; heat or water that would leave through them stays in.
* The measured data of a well are not compared with the section (the columns of the wells come with the 3D model and
  the wells extracted from it, 2.7.0).
* Migration of the expelled petroleum along the section comes in 2.8.0–2.9.0.

## Coverage

COVERAGE PMA6 (the 2D model on a section: geometry, facies by region, boundary conditions) and PMC8 in part (multi-1D
and the full simulation in 2D; 3D in 2.7.0) — RockFace Tempo 2.6.0.
