# RockFace Terra: earthworks and their volumes

## What it is for

Plan the earthworks of a site in construction stages and measure them:

* **platforms**: an outline at an elevation, with the slopes of their cut and fill;
* **line earthworks**: a road, a channel or a trench along an axis, with its grade, width and slopes;
* **external objects**: a design surface read from DXF, LandXML or a table;
* the **cut and fill** of each object and stage, and the **cut of each geological unit** — how much clay, sand or
  rock is dug out.

## Before you start

A site with a terrain (survey points, or at least the holes' collars). For the cut per unit, a geological model
(see [RockFace Terra: the terrain and the 3-D geological model](terra_model.md)).

The example site has two stages: a platform on the west and a drainage channel along the valley.

## Step by step

1. Open the **3-D model** tab, then **Earthworks**.
2. **New stage** adds a stage; give it a name. The stages run in order: each starts from the terrain the stage
   before left.
3. Add the stage's objects in the table:
   * **Kind**: platform, line or surface;
   * **Mode**: cut and fill (`cut_fill`), cut only (`cut`) or fill only (`fill`);
   * **Elevation**, **Width**, **Cut slope** and **Fill slope** (horizontal per 1 vertical);
   * **Geometry**:
     * a platform: its outline, `x y; x y; …`;
     * a line: its axis, then `|`, then its grade as `distance elevation; …` (for example
       `0 0; 100 0 | grade: 0 9.5; 100 8.5`);
     * a surface: `points: x y z; …`.
4. **Import an object…** reads a design surface from DXF, LandXML or a table into the stage.
5. Click **Compute the volumes**. The table shows each stage and object with its cut and fill, and the cut of each
   unit.
6. **Earthworks sheet…** writes the plan of all stages, with cut in red and fill in green, and the table of
   volumes. **Terrain after (LandXML, DXF)…** writes the terrain after the last stage.

## Options

| Field | What it changes |
|---|---|
| Mode | Cut and fill makes the terrain the design; cut only lowers it; fill only raises it |
| Cut slope, fill slope | The slopes around a platform or a line, horizontal per 1 vertical (1.5 = 1.5 : 1) |
| Width | The bottom width of a line earthwork |
| Grade | The elevations along the axis of a line, interpolated between the points |

## How it works

* **A platform**: inside its outline the terrain becomes its elevation. Outside, the cut slope rises and the fill
  slope falls with the distance to the outline, until they meet the terrain.
* **A line**: at each point, the distance along the axis gives the grade and the distance across it gives the slope.
  The ends of the line are cut square.
* **A surface**: the design surface replaces the terrain inside its outline (or its hull).
* **Volumes**: on a grid, the difference between the terrain before and after, by the trapezoidal rule. The cut of a
  unit is the part of the cut between the unit's top and bottom in the geological model.

## From a script

```python
s.set_earthwork_stages([
    {"name": "Stage 1", "objects": [{"kind": "platform", "outline": [[x0, y0], [x1, y0], [x1, y1], [x0, y1]],
                                     "z": 20.0, "cut_slope": 1.0, "fill_slope": 1.5}]},
    {"name": "Stage 2", "objects": [{"kind": "line", "axis": [[xa, ya], [xb, yb]], "grade": [[0, 19.0], [300, 15.0]],
                                     "width": 3.0, "cut_slope": 1.5, "mode": "cut"}]}])
r = s.earthworks()                 # {"stages": [{name, cut, fill, objects, units}], "total": {cut, fill, net}}
s.earthworks_sheet("earthworks.pdf")
rf.earthworks.read_object("design.xml")      # an external object
```

## Limits and common problems

* The volumes are as fine as the grid. The cell is about 1/300 of the terrain's size; give a smaller one in a script
  for small works.
* The slopes are plain planes from the edge of the object: berms and drainage are drawn as separate objects or
  stages.

## Coverage

COVERAGE GE1, GE2, GE3, GE4 — RockFace Terra 1.11.0.
