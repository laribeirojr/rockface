# RockFace Terra: log sections, 3-D and project files

## What it is for

A log section sets the logs of a few holes side by side along a line and joins their layers from hole to hole: the
quickest way to see how a sand thins out, where a clay lens ends or how a marker bed dips. RockFace draws it from the
site's tables, with the layers connected for you, and writes the contacts and the holes for 3-D programs.

## Before you start

* The holes need coordinates; for a section hung on elevation, their elevations too.
* The layers come from a lithology or interval table (see *Data tables*), from the holes' own layers, or from named
  tops — a depth table with a name column, such as the layer marks picked on a scanned log (see *Log designer*) or a
  file of tops opened in **Tables**.
* Open the sections with **Tables → Log sections…**, or pick the holes on the map: **Tables → Well map…**, **Pick
  holes**, click the holes in order along the section (a second click drops one), then **Make a log section…**.

## Step by step

1. **New…**: a name and the holes, in order. **Holes, in order** can be changed later.
2. What is drawn for each hole:
   * a **log design** (see *Log designer*): its columns — curves, lithology, zones, texts — side by side for every
     hole;
   * without a design, a band filled by the layers.
3. **Connect**: the lithology (a lithology table and its keyword column, or the holes' layers), a zone column of an
   interval table, or the tops of a tops table.
   * Neighbouring holes are joined by the layers they share, in order. A layer met in only one of the two ends half
     way, as a wedge.
   * **Connect by hand…**: a line between two depths of two holes, drawn dashed.
   * **Cut a connection…**: an automatic connection removed.
   * **Propose (correlation)…** (1.22.0): the explained correlation links the holes' layers into units, each with its
     confidence; **Connect by these units** sets **Connect** to the explained correlation, the links under 0.7 dashed
     and every link under 0.95 labelled with its confidence.
4. **Fill** between the lines, by a **scheme** (see *Log designer*) or with a colour and pattern of each layer's
   own; **Connection lines** on or off.
5. **Spacing**: the **true distances** at a horizontal scale 1:N, or **equal spacing** with a gap in millimetres.
   The **vertical scale** 1:N sets the depths.
6. **Hung on**:
   * **elevation**: each hole at its collar's elevation, with an elevation axis;
   * **depth**: every collar at the top, with a depth axis;
   * **a marker (flattened)**: the marker — a top's name or a layer — at the same height in every hole. Holes without
     it hang at their collars and are listed under the drawing.
7. **Deviated holes**: **vertical at the collar**, or **along their paths**: the layers drawn as a band on the path
   projected on the section, and the connections reach the path.
8. **Headers with distances**: the hole, its elevation and the distance from the one before.
9. **Export**:
   * the section as PDF, DXF, DWG, Word, SVG, EPS, EMF or a picture;
   * **Contacts as XYZ…**: every contact with its hole, name, measured depth, TVD, x, y and elevation, for gridding
     and 3-D programs;
   * **Holes in 3-D (VTK)…**: the paths as polylines with the measured depth, the lithology and the columns of a
     depth table as point data (ParaView and other 3-D programs); **(OBJ)…**: the paths as polylines.
10. **3-D view…**: the holes in an oblique view, turned and tilted, with a vertical exaggeration, coloured by the
    lithology or by a curve of a depth table; exported to PDF, PNG or SVG.
11. **Project files**: **Tables → Export → Save as a project file (.rfterra)…** keeps the site's tables, log
    designs, schemes, base maps, the well map, the coordinate system and the log sections in one file; **Open a
    project file (.rfterra)…** brings them into this or another site (items of the same name are replaced).

## How it works

* The layers of two neighbouring holes are matched by the longest common sequence of their names: the most layers
  joined in order, so that no two connection lines cross. A layer that appears twice in a hole keeps its occurrence
  (`sand#2`).
* A depth goes down at the vertical scale: 1:200 puts 5 mm for each metre. With elevation, the highest collar is at
  the top; flattened on a marker, each hole is moved so that its marker falls on the same line.
* With true spacing, a hole's place is the distance along the line from hole to hole, at the horizontal scale.
* Along a path, a point of the hole is placed by its TVD and by its horizontal offset along the section's direction
  at that hole.

## From a script

```python
s = prj.terra_example()
s.new_log_section("A-A", ["SP-01", "SP-02", "SP-03"], hscale=1000, vscale=200)
s.write_log_section("A-A", "A-A.pdf")
s.write_log_section_contacts("A-A", "contacts.csv")
print(s.holes_along([(583000, 7277000), (583400, 7277150)], 20.0))
s.write_holes_vtk("holes.vtk")
s.write_project("site.rfterra")
```

## Limits and common problems

* Only neighbouring holes are connected; a layer is not followed past a hole that lacks it.
* Fills between two lines take the colour of the upper layer of the left-hand hole.
* A section is one sheet as large as it needs; set the scales to fit a page.
* The 3-D view is a drawing, not an interactive scene; VTK files open in 3-D programs.

## Coverage

COVERAGE ST25, ST26, ST27, ST28 — RockFace Terra 1.20.0.
