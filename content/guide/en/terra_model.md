# RockFace Terra: the terrain and the 3-D geological model

## What it is for

Build the ground of a site in three dimensions:

* the **terrain**, from survey points, edges and point clouds, under the site's own maps and orthophotos;
* the **geological model**, a stack of surfaces made from the boreholes: the top of every unit down to the bottom
  of the model;
* its **outputs**: a virtual borehole at any point, sections cut from the model, the solids of each unit with their
  volumes, and the model in DXF, IFC, LandXML and OBJ.

The model is made from the holes each time. A change of a layer or of the terrain changes it.

## Before you start

A site with holes that have coordinates, a ground elevation and layers with a **unit** (AT, AL, SR…). Terrain points
are optional: without them the terrain is made from the holes' collars.

The example site has a topographic survey, a fault in its model and two earthwork stages.

## Step by step — Terrain and maps

1. Open the **3-D model** tab, then **Terrain and maps**.
2. Click **Import points…** and choose one or more files:
   * text (CSV, TXT, XYZ, PTS), with or without titles, any separator, the decimal comma;
   * spreadsheets (XLSX, ODS);
   * DXF (points, 3-D faces, 3-D polylines and polylines at an elevation — the polylines become edges);
   * LandXML (the points of a surface, CgPoints and breaklines);
   * point clouds: ASCII PLY and LAS. A large cloud is thinned on the grid of **Thin on a grid of**.
3. Tick or untick **The holes' collars are terrain points**.
4. Under **Maps and orthophotos**, **Add a map…** places a picture by the world file beside it (.pgw, .jgw, .tfw,
   .wld), or by its bounds `[x0, y0, x1, y1]`. Set its opacity (0–1); the maps are drawn in the order of the table.
5. Add **points of interest**: a name, x, y, a kind (landmark, access, utility, building, water, benchmark, other)
   and notes.
6. Click **Save**. The maps and points of interest show on the **Map of the points** too. **Terrain sheet…** writes
   the contours with the holes and the points of interest (PDF, DXF, Word).

## Step by step — The geological model

1. Open **Geological model**.
2. Choose the settings (see *Options*): the grid cell, how the layers follow the terrain, the interpolation, a
   master borehole, the edges, the bottom, the order of the units and the holes to exclude.
3. Add **faults** (a line in plan, the downthrown side, the throw — one value, or `SAP 1; RO 2` per unit — and the
   unit it starts from), **erosion surfaces** (points and the unit that fills the eroded space) and **landslides**
   (an outline, a slip surface and a displacement).
4. Click **Build the model**. The table shows each hole's status — master, compatible, incompatible, excluded, no
   layers, outside the edges — and its largest miss. The alerts are the check of the final model.
5. The block diagram shows the model from the direction chosen in **Seen from**, **Height** and **Exaggeration**.

## Step by step — Outputs

1. Type a point (x, y) and click **Virtual borehole**: the layers of the model there. **Profiles at the holes (CSV)…**
   writes the model's layers at every hole.
2. **Solids and volumes**: the volume of each unit. Limit them with:
   * **Volume limit**: `x0 y0 x1 y1 zmin zmax`;
   * **Vertical offset**;
   * **Interfaces cut by the limit** (untick to keep them whole above and below);
   * **Visible units**.
3. Export with **DXF…**, **IFC…**, **LandXML…** or **OBJ…**.
4. **Plan…** writes the thickness or the top of a unit, or the terrain, as contours. **Block diagram…** writes the
   picture of the model.
5. A section can be **cut from the model**: in a section's settings, choose the model as its source
   (`source="model"` in a script).

## Options

| Field | What it changes |
|---|---|
| Grid cell | The size of the model's cells (0 = about 40 000 cells over the edges) |
| Layers | Following the terrain: the thicknesses are interpolated and stacked under the terrain. Horizontal: the elevations of the contacts are interpolated |
| Interpolation | Linear on the triangles of the holes, with the nearest hole outside them; or inverse distance |
| Master borehole | Its sequence of units wins where the holes disagree |
| Edges of the model | The site's boundary, or the hull of the holes; with a margin |
| Bottom of the model | The elevation of the bottom; empty = 2 m below the deepest end of the holes |
| Order of the units | Units that come first, in this order |
| Excluded holes | Holes left out of the model |

## How it works

* **The terrain model** is a triangulation of the points (Delaunay). The edges are followed: their vertices and
  points along them are part of the triangulation.
* **The order of the units** comes from the holes: a unit above another in a hole comes first. When the holes
  disagree, the master borehole wins, otherwise the unit with the smaller mean depth.
* **Each hole** becomes a column of contact elevations. A unit missing from a hole has no thickness there. A unit
  below the end of a hole takes the thickness of the nearest hole that crossed it.
* **The surfaces** are interpolated on the grid and kept in order everywhere. The unit at the bottom goes down to the
  bottom of the model.
* **Faults**: the holes on the downthrown side are moved back by the throw, the surfaces are interpolated, then the
  downthrown side is moved down again. The step stays on the fault.
* **Erosion** cuts every contact above its surface; the eroded space is filled by its unit. A **landslide** moves the
  material above its slip surface, inside its outline, by its displacement.
* **The check of the final model**: each hole's logged contacts against the model at the hole, the order of the
  surfaces, incompatible and excluded holes, holes outside the edges.
* **Solids**: the cells of a unit become a closed triangulated solid (top, bottom and walls). Its volume is computed
  from the solid; the table of volumes adds the thickness of every cell.
* **IFC**: IFC4, one geographic element per unit with a triangulated face set in metres and the unit's colour.
  **LandXML**: the terrain and the top of every unit as TIN surfaces. **DXF**: 3-D faces on a layer per unit.

## From a script

```python
s = prj.terra_example()
s.import_terrain("survey.csv", replace=True)          # or .xlsx, .ods, .dxf, .xml, .ply, .las
s.set_maps([{"path": "ortho.png", "opacity": 0.6}])   # placed by ortho.pgw
s.set_geomodel(mode="terrain", faults=[{"line": [[x0, y0], [x0, y1]], "side": "right", "throws": {"RO": 2.0}}])
m = s.geomodel()                                      # order, units, volumes, holes, alerts
s.virtual_borehole(x, y)                              # the layers at a point
s.export_geomodel("model.ifc")                        # .dxf, .ifc, .xml (LandXML), .obj
s.geomodel_sheet("block.pdf", kind="block", azimuth=225, exaggeration=5)
mm = rf.geomodel.compute(prj.raw, s.id)               # the model itself: contacts_at, solids, along
```

## Limits and common problems

* The model is only as good as the holes: between far-apart holes it is an interpolation. Read the alerts and the
  holes' misses.
* LAZ clouds are not read: decompress them to LAS first. Rotated world files are not supported.
* Online maps are not used: RockFace works without the network.
* Large models: the cell is raised when the model would have too many cells, and an alert says so.

## Coverage

COVERAGE G3, G4, G15, G16, G17, G18, G19 — RockFace Terra 1.11.0.
