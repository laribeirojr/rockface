# RockFace Tempo: the interactive 3D view, the results on seismic and geocellular models

## What it is for

The results of a basin model are read together with what the project already has. RockFace Tempo:

* turns a **3D model in an interactive view** — at any age, from any direction, cut by slices, coloured by layer or
  by a result;
* draws the results of a section on its **seismic** (a SEG-Y file): the horizons of the model, the contours of
  temperature, reflectance, overpressure or transformation, and the wells near the line;
* takes a **geocellular model** (a corner-point grid with its facies and properties, as written by reservoir
  modelling programs) into a 3D model, so that the forward model runs with its facies.

## Before you start

* A **3D model** for the view and the geocellular grid, a **section** (or a cut of a 3D model) for the seismic
  (*the 2D model on a section*, *the 3D model from maps*).
* A SEG-Y file: in depth (m), or in two-way time (ms) with a time–depth table.
* A GRDECL file (SPECGRID, COORD, ZCORN, ACTNUM and properties such as FACIES, PORO, NTG) in the project's
  coordinates and depths.

## Step by step

1. **3D model** tab, **Save and compute** (or the history already computed), then **Interactive 3D view…**: drag on the
   block to turn it, the wheel to zoom; on the right the quantity, the time step, the vertical exaggeration
   (automatic or typed) and the four slices (west, east, south, north) that cut the block to show its inside;
   **Reset the view**; **Save the plot…** writes the view as PDF, SVG or PNG.
2. **Section (2D)** tab, **On the seismic…**: the SEG-Y file, its vertical axis (depth, or time with the table as
   `0 1800; 2000 3500; 4000 7000` — pairs of milliseconds and metres), the result whose contours are drawn;
   **Show**. **Keep it with the section** stores the file's place and axis in the model. On the 3D model tab,
   **Cut on the seismic…** does the same along the cut of the lower plot.
3. **3D model** tab, **Geocellular model…**: the grid; **Read the grid** lists its size, active cells and
   properties; the facies property and, with **+**, the lithology of each facies code (codes not listed keep the
   layer's lithology); the properties to keep as maps (`PORO, NTG`); optionally the carrier's net-to-gross and
   porosity from NTG and PORO; **Take it into the model**. Compute the model again to use them.

## How it works

* **3D view.** An orthographic projection with the viewer's azimuth (0° from the south, clockwise) and elevation;
  only the faces turned towards the viewer are drawn, from the farthest to the nearest (the painter's algorithm:
  Newell, Newell & Sancha 1972). The slices keep a range of columns along x and y, so the cut faces show the inside.
* **SEG-Y.** RockFace reads and writes the files by its own code after the SEG standard (SEG Y rev 1, 2002): the
  textual header (EBCDIC or ASCII), the binary header (sample interval, samples per trace, sample format: IBM or IEEE
  floating point, integers of 4, 2 or 1 bytes), and from every trace header the coordinate scalar, the CDP position
  (or the source's), the inline and crossline numbers and the delay. The traces near the line (within twice their
  spacing, at least 100 m) are placed at their distance along it; a time section is converted to depth by the table
  (extended at the ends with its last interval velocity).
* **Contours.** At every column of the section the depth where today's result crosses each level; the horizons are
  the model's today.
* **ILLUSTRATIVE seismic.** `example_seismic` (from a script) writes a synthetic depth section of the model itself: the acoustic impedance of
  each layer from its lithology and porosity (Gassmann on the critical-porosity frame, as in the geomechanics),
  interpolated between the columns, the reflection coefficients (Z2 − Z1)/(Z2 + Z1) convolved with a Ricker wavelet
  of 120 m (Ricker 1953). It is a synthetic seismogram, not a recorded line.
* **Geocellular grids.** The corner-point layout of the OPM Flow Reference Manual (2023): the pillars of COORD, the
  eight corner depths of ZCORN, one value per cell for the properties (repeats as `n*v`). At every column of the 3D
  model the nearest column of active cells is taken; in every layer the cells whose centre lies between its top and
  base give the facies (the most frequent code) and each property (the mean). The facies become a facies map of the
  layer — a grid of codes with the lithology of each — and the properties become grids of the project.

## What was checked

* **3D view**: the screen axes are orthonormal; from the south only the south face of the sides is drawn (east and
  west are edge-on, north is behind), every top cell shows from above, the faces come farthest first, and slices of
  3 × 4 columns leave 12 top cells and cut faces.
* **SEG-Y**: the IBM number of the classic example, C276A000 hexadecimal, is −118.625 both ways; IEEE and IBM files
  written and read back give the traces, coordinates (with a scalar of −100), sample interval, delay and textual
  header; traces are placed at their distance along a line and a trace off the line is left out; a time–depth table
  of 2000 m/s converts the samples exactly.
* **ILLUSTRATIVE seismic**: on the ILLUSTRATIVE section the strongest reflection near Top Salt (halite against chalk)
  lies within 12 m of the model's horizon in traces at the start, the middle and the end of the line; the 80 °C
  contour lies where the column's temperature is 80 °C (within 0.5 °C).
* **Geocellular grids**: a column of two cells on tilted pillars gives the centres of the corner-point geometry, the
  inactive cell and the defaulted value (`1*`); a grid written and read back is the same; a grid whose COORD is short
  is refused. Over the ILLUSTRATIVE 3D model a grid with shale (code 2) east of the middle in the Miocene makes the
  Miocene shale in exactly the columns east of the middle and leaves the others as they were; PORO and NTG become
  grids, and the carrier takes the mean net-to-gross and porosity.

## From a script

```python
b = prj.tempo_model3d_example()                            # ILLUSTRATIVE
b.view3d_plot("block.pdf", key="temperature", az=140, el=28, slices=(0, 3, 1, None))
g = b.example_geocellular("model.grdecl", codes={"Top Miocene": (2, 420000.0)})
a = b.geocellular(g, legend={2: "shale"}, props=("PORO",), carrier=True)
print(a.facies_maps, a.carrier)
s = prj.tempo_section_example()
f = s.example_seismic("line.sgy")
s.set_seismic(str(f), "depth")
v = s.seismic_view(key="ro")
s.special_plot(v, "on_seismic.pdf", "seismic_section")
seis = prj.read_segy(f, "depth")
print(seis.summary())
```

## Limits and common problems

* The 3D view draws the block's outer and cut faces with flat colours; it is for looking and saving pictures, not
  for interpreting inside the program. For volume rendering, the block's VTK goes to ParaView.
* RockFace does not interpret seismic: the horizons are the model's. A SEG-Y line must share the project's
  coordinates; traces farther than twice their spacing from the line are not shown. A time section needs a
  time–depth table.
* The geocellular grid is sampled at the model's columns and layers (the model does not take its cells one by one);
  a layer gets a facies map only where a code of the legend appears. The grid must be in the project's coordinates
  and TVDSS depths; rotated MAPAXES are not applied.

## Coverage

COVERAGE PMJ3 (2D and 3D viewers with overlays through time: the interactive 3D view), PMJ5 (results shown with the
seismic and well data) and PMJ6 (geocellular models taken in for forward modelling) — RockFace Tempo 2.11.0.
