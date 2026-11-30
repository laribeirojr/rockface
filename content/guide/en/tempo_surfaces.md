# RockFace Tempo: surfaces, maps and the well section

## What it is for

A basin model is built from **surfaces**: the depth of each horizon over the area. In Tempo's **Surfaces** tab you
bring them in, make them from points or from the well tops, combine them, tie them to the wells, and write them out;
the **Map** tab draws any of them with its contours and the wells, and the **Well section** tab correlates the tops of
several wells.

## Before you start

* The project's coordinate system set, and horizons with tops in wells that have positions (*RockFace Tempo: the
  earth model, wells and stratigraphy*) — or the **ILLUSTRATIVE basin**.
* Grids from other programs as **ZMAP+**, **IRAP classic ASCII** or **XYZ** text files.

## Step by step

1. **Import a grid or points…** reads a ZMAP+ or IRAP file as a grid of the project; an XYZ file of scattered points
   becomes a *points* object, ready to be gridded.
2. **Gridding**: choose the data (*tops of* a horizon, or a points object), the **method**, the geometry (a new grid
   around the data with its **cell** and **margin**, or the same nodes as an existing grid), the **tension** (minimum
   curvature only), a name and the horizon it belongs to, and press **Make the grid**. The report gives the misfit at
   the data points; kriging also saves the map of its standard error.
3. **Map calculator**: grid A, an operation (+, −, ×, ÷, minimum, maximum, isochore) and grid B or a number. The
   isochore of two depth grids is the thickness between them (never negative).
4. **Tie to the well tops**: a surface linked to a horizon is corrected so that it passes through that horizon's tops
   — the misfit at each top is interpolated and added, fading back to the surface away from the wells, so the shape
   between the wells is kept. A new grid is saved, the original kept.
5. **Export the grid…** writes ZMAP+ (.zmap), IRAP classic ASCII (.irap) or XYZ (.xyz) by the extension.
6. **Map** tab: pick a grid; **Contours** and **Interval** (automatic or typed); **Save the map…** writes PDF, DXF,
   SVG or PNG, with the colour bar, the wells, a scale bar, the north arrow and the coordinate system.
7. **Well section** tab: tick the wells (drag to reorder), choose **Flatten on** a horizon or keep depth, **Draw the
   section** and **Save the section…**. The intervals are coloured by horizon and the tops joined between wells.

## How it works

* **Grids.** A grid is regular — nodes at *x0 + i·dx*, *y0 + j·dy*, optionally rotated — with undefined nodes where
  there is no data. Grids of the project are stored compressed in the project file.
* **Minimum curvature** finds the smoothest surface through the points (Briggs, 1974), solved as a sparse least-squares
  problem; **tension** between 0 and 1 relaxes the curvature toward a membrane, which avoids overshoots between
  steep data (Smith & Wessel, 1990). **Triangulation** is linear inside the data's hull; **inverse distance** weighs
  the nearest points by a power of their distance; **nearest point** copies the value of the closest point;
  **kriging** uses the variogram fitted to the points (as in RockFace Terra's 3-D model) and gives its error.
* **Tying** krigs the misfits at the tops with a known mean of zero (simple kriging, a Gaussian covariance whose range
  is the median distance between neighbouring tops) and adds them: the tops are honoured and the correction fades to
  nothing far from the wells. With one or two tops the whole surface is shifted by their mean misfit.
* **Formats.** ZMAP+ is written column by column from the top row down, with its null value; IRAP classic ASCII row by
  row from the origin; both read back identically. XYZ is three columns separated by spaces, commas or tabs.

## What was checked

* On the ILLUSTRATIVE basin, with 80 points of a known smooth surface: minimum curvature 1.9 m RMS and kriging 3.2 m
  RMS inside the data's hull.
* Tying the eight interpreted surfaces (built with a smooth error of up to 25 m) to the six wells' tops lowered the
  error of seven of them; the mean RMS over the area went from 7.2 to 6.1 m. Gridding the misfits by minimum
  curvature instead made six of the eight worse — that is why it is not the default.
* Grids written as ZMAP+ and IRAP and read back give the same values and geometry; the layout of both was checked
  against the source code of an independent open reader.

## From a script

```python
e = prj.earth()
rep = e.grid_points("Top Salt", "Top Salt (kriged)", method="kriging", cell_m=500, margin_m=2000)
print(rep["n"], rep["misfit_rms"])
e.tie_grid("Top Salt (ILLUSTRATIVE interpretation)")
e.write_grid("Top Salt (kriged)", "top_salt.zmap")
e.import_grid("base.irap", horizon="Base Salt")
e.write_map("top_salt.pdf", "Top Salt (kriged)")
e.write_section("section.pdf", ["W-1", "W-2", "W-3"], flatten_on="Top Salt")
```

`rf.Grid`, `rf.read_grid`, `rf.write_grid` and `rf.grid_points` work without a project.

## Limits and common problems

* Kriging needs a grid without rotation.
* CPS-3 ASCII is not read yet; export it as ZMAP+ or IRAP classic ASCII from the other program.
* Gridding outside the data's hull extrapolates (triangulation leaves it undefined): keep the margin modest.
* A surface without a horizon cannot be tied: give it its horizon when it is made or imported.

## Coverage

COVERAGE PMA5 (maps as the model's input: loaded, created, edited, regridded) — RockFace Tempo 2.1.0.
