# RockFace Tempo: the 3D model from maps

## What it is for

A section tells the history along one line. A **3D model** tells the history of a whole area of the basin: the
source rock is mature in the deep south-east and immature on the high to the north-west, a facies change runs across
the block, the erosion is deeper on one flank, the rift was stretched more on one side. Heat and water move in every
direction, not only along a line. The **3D model** tab builds the model from the project's maps and runs the burial,
temperature, maturity, pressure and generation of the whole block through time. It gives you:

* a **grid of columns** over a rectangle of the map, the depths of the horizons read from the project's **depth
  surfaces tied to the wells' tops**;
* **facies by polygon** and **facies maps** (a grid of codes and a legend from code to lithology);
* **boundary conditions from maps**: the paleo water depth and the heat flow as maps at ages, the stretching factor
  of a rift and the thickness of an erosion as maps;
* heat and overpressure **exchanged with the neighbouring columns** (3D), or each column on its own (multi-1D);
* the work each column does on its own run on **several cores**;
* the **calibration of a 1D model adopted** by the 2D and 3D models, and the **wells extracted** from the block and
  compared with their measurements;
* at any age, **maps** of a quantity on a horizon with contours and the wells, an oblique **block diagram**, and
  **cuts** west–east or south–north; the block in **VTK** for 3D viewers and a CSV of the maps today.

## Before you start

* The horizons with their ages, a **depth surface for every horizon** and the wells with their tops (*RockFace Tempo:
  the earth model, wells and stratigraphy*), and a 1D model with its lithologies, roles, events and settings
  (*RockFace Tempo: lithologies and the basin model* and the following pages): a 3D model starts from a 1D model and
  takes its layers and settings.
* The maps you want to use as grids of the project (*Surfaces*): the facies codes, the water depth or the heat flow
  at some ages, the stretching factor, the eroded thickness.
* The **ILLUSTRATIVE basin** already has an ILLUSTRATIVE 3D model over its whole 40 × 40 km block, a column every
  8 km (6 × 6), with invented maps: the stretching factor of the rift from 2.2 in the north-west to 1.8 in the
  south-east, the eroded Oligocene shale from 450 m to 150 m the same way, and the Miocene shaly sandstone turning to
  shale inside a polygon in the east.

## Step by step

1. **3D model** tab: choose the **3D model**, or **New 3D model…**: a name, the 1D model whose layers and settings it
   takes, the **column spacing** and the rectangle (west, south, east and north edges, at first where all the
   horizons have a surface).
2. The grid is described above the tables: the number of columns in each direction, their spacing and the size of the
   block. Change the **column spacing** to sample the block again; **Read the surfaces again** after the surfaces or
   the tops changed.
3. **Heat and pressure**: *exchanged with the neighbouring columns (3D)* or *each column on its own (multi-1D)*.
   **Processes**: how many processes do the work each column does on its own (1, or *one per core*).
4. **Facies by polygon**: a row per polygon — the layer, the corners as `x y; x y; x y` in the project's coordinate
   system, and the lithology inside.
5. **Facies maps**: a row per layer — the grid of codes and the legend `1: sandstone; 2: shale`.
6. **Boundary conditions from maps**: a row per map — what it is, the age (Ma) for the water depth and the heat flow
   or the horizon for an erosion (empty for β), and the grid.
7. **Adopt the calibration**: choose a calibrated 1D model; its heat-flow factor, its rift and its permeability
   factors become the 3D model's.
8. **Save and compute**. The summary gives, over the block today, the range of temperature at the top of each layer
   and of the transformation ratio of the source rocks, then at each well inside the block the misfit of the nearest
   column against the measurements kept in the well's 1D models (number, rms and bias of the temperatures, %Ro,
   pressures and porosities), and the warnings with the number of columns where they apply.
9. In the two panes choose the **picture** — a map on a horizon (choose the horizon), the block, or a cut (west–east
   or south–north, and which row or column) — and move the **age** slider; **Save the plot…** writes it as PDF, DXF,
   SVG or PNG. **Export the block (VTK)…** writes the block at the age of the lower pane; **Export the maps today
   (CSV)…** writes per column the depth, temperature, %Ro and overpressure of every horizon.

## How it works

* **The grid.** The rectangle is cut into nx × ny columns, the first and the last on its edges. The depth of every
  horizon at every column is read from its depth surface after the surface is tied to the wells' tops: the misfits at
  the tops are kriged and added, so the model honours the tops and keeps the shape of the surface between the wells
  (as for the surfaces of *RockFace Tempo: the earth model*). A horizon above the one over it makes a layer of no
  thickness there (a warning).
* **Each column** is a 1D model: the layers with the column's thicknesses, the lithology from the first polygon that
  contains the column, else from the facies map (the nearest code), else the layer's own; the erosions with the
  thickness read from their map (none where it is zero); the water depth and the heat flow read from their maps at
  each age (a table per column), or the 1D model's water depth scaled to the column's present water depth; the
  stretching factor of a rift read from its map. Compaction is vertical; all the columns share their time steps.
* **Heat and overpressure in 3D.** Every time step solves, implicitly and in one system, the conduction (and the
  compaction flow) of every column and between the cells of each column and of its four neighbours, east–west and
  north–south. Two cells exchange through the part of their sides that overlaps in depth: per unit area of the column
  the conductance is the overlap × the harmonic mean of the two conductivities (or k/μ for the water) ÷ the square of
  the spacing in that direction — the two-point flux of the finite volumes on columns that are not aligned in depth
  (Hantschel & Kauerauf 2009). The sides of the block are closed. The solid thicknesses of all the columns are
  corrected together until the coupled run reproduces every present thickness to 1 m.
* **Maturity and generation** of 2.3.0 and 2.5.0 in every column, on the 3D temperatures.
* **Several cores.** The compaction, the generation and, in multi-1D, the whole run of each column are independent;
  they are shared among processes, each reading the project file. The coupled heat and pressure are one system per
  time step and run in one process. The answer is the same with one process or several.
* **Wells and calibration.** The column nearest a well stands for it. The measurements of the well's 1D models
  (temperatures, reflectances, pressures, porosities) are compared with that column at their depths. *Adopt the
  calibration* copies the 1D model's heat-flow factor, rift and permeability factors: the trends calibrated in 1D are
  passed to the 2D and 3D models.
* **The block in VTK.** Every cell present at the age is a hexahedron (the column's square, its top and base, z up in
  metres) with the layer, temperature, %Ro, overpressure, porosity and transformation ratio, in the legacy VTK format
  that ParaView and other 3D viewers read.

## What was checked

* **Steady 3D conduction** against the closed form for a block heated from below by a heat flow that changes as a
  cosine in both directions (the top at a fixed temperature, closed sides), on 24 × 16 columns of 50 cells: the
  lateral part of the temperature agrees within 2.4·10⁻⁴ of its size.
* **Identical columns give the 1D answer**: four alike columns exchanging heat and water have the temperatures of
  the 1D run to 10⁻¹⁰ °C and its overpressure to 0.001 MPa (the solids fitted on the coupled run).
* **Several processes give the same answer** as one, value for value.
* **The maps reach the columns**: on the ILLUSTRATIVE block the north-west corner has 450 m of eroded Oligocene and a
  stretching factor of 2.2, the south-east corner 150 m and 1.8; the Miocene is shale inside the eastern polygon; a
  facies map and heat-flow maps at two ages give each column its lithology and its table.
* **The exchange smooths lateral changes**: on the ILLUSTRATIVE block (36 columns 8 km apart) the largest step of
  temperature between neighbouring columns on top of the source rock is 16.4 °C with each column on its own and
  12.7 °C with heat exchanged; today it is 80 to 132 °C there, its transformation ratio 27 to 94 %.
* **The wells**: at T1, 5.7 km from the nearest column of that grid, the column against the ILLUSTRATIVE measurements
  gives an rms of 4.1 °C, 0.05 %Ro, 2.1 MPa and 0.05 in porosity.
* The whole ILLUSTRATIVE block takes about 45 s on two cores.

## From a script

```python
import rockface.api as rf


def main():
    prj = rf.create("basin.rockface")
    m = prj.tempo_example()                                # ILLUSTRATIVE
    b = prj.tempo_model3d_example()                        # 6 × 6 columns
    b.set_block(workers=0)                                 # one process per core
    bh = b.model3d()                                       # heat and overpressure exchanged (3D)
    print(bh.horizon_map("Base Salt", "tr"))               # (ny, nx) today
    print(b.well_misfits())
    b.write_plot("tr.pdf", kind="map_tr", horizon="Base Salt")
    b.write_plot("block.svg", kind="block_temperature", age=66)
    b.write_plot("cut.png", kind="cut_ro", line="y")
    b.write_vtk("block.vtk")
    n = prj.new_model3d("ILLUSTRATIVE area", box=[405000, 7605000, 435000, 7635000], spacing_m=5000, like=m)
    n.set_facies_polygons("Top Miocene", [{"polygon": [(425000, 7600000), (440000, 7600000), (440000, 7640000)],
                                           "lithology": "shale"}])
    n.set_maps(beta="Rift stretching factor (ILLUSTRATIVE)")
    n.adopt_calibration(m)


if __name__ == "__main__":                                  # needed when several processes are asked
    main()
```

## Limits and common problems

* Each column takes about a second; a fine spacing multiplies the time (at most 2500 columns). The coupled heat and
  pressure run in one process, so more cores shorten only part of the run.
* The columns are vertical and stay at their map positions; faults are present through the offsets of the surfaces,
  not as bodies with their own properties (faults that let fluids through or not come with migration, 2.9.0); salt
  that flows and structural restoration come with the special modules (2.10.0).
* The conductivity and the permeability are the same in every direction, and the sides of the block are closed.
* A facies is given per layer, by polygon or map: a 3D grid of cells with its own facies (a geocellular model) is not
  read yet.
* RockFace has no seismic: the results are shown with the wells and the maps of the project.
* The results are computed again when asked, not kept in the project; the block and the maps can be exported.
* Migration of the expelled petroleum comes in 2.8.0–2.9.0.

## Coverage

COVERAGE PMA7 (the 3D model from maps and facies maps; fault properties with migration), PMC8 (multi-1D and the full
3D simulation), PMC10 (several cores), PMJ4 (wells extracted, calibration passed from 1D), PMJ3, PMJ5 and PMJ6 in part
— RockFace Tempo 2.7.0.
