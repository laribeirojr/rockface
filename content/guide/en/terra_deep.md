# RockFace Terra: from the shallow to the deep

## What it is for

One project can hold the holes of a site investigation and the wells of an oil field. This page puts them together,
so that what the suite does for one serves the other:

* the site's borings and wells go to the **register of wells** with their paths as trajectories, and the project's
  other wells around the site are listed in the site's coordinates;
* the **rock** of a rotary or mixed boring is described in **Petro**, as a whole-core sample of its well;
* the **box photographs** go to the **Atlas** as photographs of the core and become one strip of core in **MC**;
* the curves of **MC** (natural gamma, resistivity… from a LAS file) sit **beside the SPT** in a Terra table and a
  log design, and the SPT N goes to MC beside the logs;
* the holes and the wells around the site go to **3-D** together;
* the holes are written as **DIGGS 2.6** (and DIGGS files are read), **IFC 4.3**, **WITSML 1.4.1.1** and an **OSDU**
  manifest.

The questions over the holes ("which holes have N > 30 above 5 m?") are in **Explorer → Boreholes** (*RockFace
Explorer: the boreholes*).

## Before you start

* A site with holes that have positions (and, for the paths, final depths, inclinations or surveys).
* For the rock in Petro: a layer of rock (texture *rock* or origin RO); the core runs and their boxes, from the
  **Rock** tab (*RockFace Terra: rotary and mixed borings*), fill in the core and box numbers and the recovery and IQR.
* For the boxes: the box photographs of the hole (**Rock → Core boxes**).
* For the logs beside the SPT: a LAS file of the hole, or the hole's well already having curves in MC.
* For the wells around the site: wells of the project with a latitude and longitude (and, for 3-D, a trajectory).

## Step by step

1. Open a hole in the **Hole** tab and press **Shallow to deep…**.
2. **Put the holes in the register**: every boring and well of the site becomes a well named "<site> <hole>", with
   its latitude and longitude and its path as the trajectory (the survey of the hole, or its inclination and
   azimuth; the datum is the ground elevation). The table shows, for each, its logs, descriptions, images and path.
   **Take them out** unlinks them (the wells and what hangs on them are kept).
3. **Wells within**: the other wells of the project around the site, nearest first, with their distance, depth and
   logs.
4. **Describe the rock in Petro**: each rock layer of the hole becomes a description — whole core, between the
   layer's depths, the core runs and boxes it covers, its colour and description, and in the observations the
   recovery, IQR, fracturing, alteration and coherence of the runs. Pressed again, the same description is updated.
5. **Boxes to the Atlas and MC**: each box photograph goes to the Atlas on the rock description it overlaps most;
   the boxes become one strip of core in MC, the channels of each box found and laid end to end.
6. **Import a LAS file…** puts its curves on the hole's well in MC. **SPT to MC** writes the N as a curve there, one
   value at each test's depth.
7. **The logs beside the SPT** makes a depth table with the SPT N and the MC curves of all the holes' wells, and a log
   design with the depth, the lithology, the N and the curves side by side (open them in **Tables** and
   **Tables → Log designer…**).
8. **Holes and wells in 3-D (VTK)…**: the holes with their lithology, N and the table's curves, and the wells around
   the site along their trajectories with their curves, for ParaView and other 3-D programs. A file beside it lists
   which line is which hole or well.
9. **Exchange**: **DIGGS 2.6…**, **Read DIGGS…**, **IFC 4.3…**, **WITSML…** (a folder) and **OSDU…**.

## How it works

* **DIGGS 2.6** (Data Interchange for Geotechnical and Geoenvironmental Specialists): a Borehole for each hole with
  its reference point and centre line in the site's CRS, a linear reference system along it in metres, the dates,
  the total depth, the purpose and the water strikes; the layers as a LithologySystem (classification, description,
  colour, the two textures as constituents, the state, the origin); each SPT as a Test with its N and its drive sets
  (blows and penetration of each segment). The reader takes the lengths in the units of the file (feet, inches) to
  metres, a geographic position to the site's CRS (latitude first, unless the file labels its axes otherwise; a
  latitude beyond 75° is reported) and creates or updates the holes.
* **IFC 4.3 ADD2**: an IfcSite placed by an IfcMapConversion in the site's projected CRS; each hole an IfcBorehole
  with its path as the axis, its depth of water in Pset_BoreholeCommon and its purpose in
  Pset_GeotechnicalAssemblyCommon; each layer an IfcGeotechnicalStratum (SOLID) — a thin tube along the hole,
  coloured by its texture — with its colour and texture in Pset_GeotechnicalStratumCommon and the median N of its
  tests in Pset_SolidStratumCapacity, aggregated into its borehole.
* **WITSML 1.4.1.1**: for each hole the well, the wellbore, the trajectory (its stations), a log with the SPT N and
  the curves of a depth table, and a mud log with the layers as geology intervals.
* **OSDU**: a manifest with a Well and a Wellbore per hole and the work-product components WellboreTrajectory,
  WellLog (the SPT) and WellboreMarkerSet (the tops of the layers); the data of each travel in its extension
  properties. The schema versions are in the program: check them against the platform before ingestion.
* The wells' north and east are added to the site's grid as they are: the convergence of the meridians is not
  applied, which matters only kilometres away.

## What was checked

* **DIGGS**: the file of the ILLUSTRATIVE synthetic site (36 holes, 117 layers, 330 SPT with their drive sets and
  the water strikes) validated against the DIGGS 2.6 schema; read back into another site, every position, depth,
  layer, SPT and water reading came back the same. An example published with the DIGGS schema, in feet and with the
  longitude first, was read into metres at the right place.
* **IFC**: the file of the same site checked by an independent IFC toolkit against the IFC 4.3 ADD2 schema and its
  rules (no issue), and the geometry of all 117 strata built by it.
* **WITSML and OSDU**: read back by RockFace (stations, intervals, curves); every reference of the OSDU manifest points
  to a record of it. Neither was checked against the platforms' own validators.
* **Petro, Atlas and MC**: the descriptions are updated, not doubled, when made again; each box photograph lands on
  the description it overlaps; the N in MC is the N of each test, at its depth.

## From a script

```python
s = prj.terra_example()
s.link_wells()
print(s.well_links()[0])
for w in s.wells_near(10000):
    print(w["well"], round(w["distance_m"]), w["logs"])
print(s.describe_rock("SM-02"))
s.import_hole_las("SM-02", "SM-02.las")
t = s.logs_table()
s.logs_design(t.name)
s.spt_to_mc("SP-05")
s.write_deep_vtk("holes_and_wells.vtk", table=t.name)
s.write_diggs("site.diggs.xml")
s2 = prj.read_diggs("other_site.xml")
s.write_ifc("site.ifc")
s.write_witsml("witsml_folder")
s.write_osdu("site.osdu.json")
```

`rf.terra_deep` has the pieces (`link`, `wells_near`, `describe_rock`, `boxes_to_atlas`, `logs_table`, `to_mc`,
`write_vtk`, `write_diggs`, `read_diggs`, `write_ifc`, `write_witsml`, `osdu_manifest`).

## Limits and common problems

* Only borings and wells (SP, SM, SR, ST, PI, PM, PZ, PMV, PP) go to the register and to DIGGS, IFC, WITSML and OSDU;
  the penetration and in-situ tests (CPT, DMT…) stay in Terra.
* DIGGS has many more objects (samples, laboratory tests, CPT soundings…): the reader takes boreholes, lithology,
  SPT and water strikes, and leaves the rest.
* The strata of IFC follow the hole: they are not the 3-D model's units (those go to IFC from the 3-D model page).
* A well without latitude and longitude cannot be placed near the site; a well without a trajectory is listed but
  not drawn in 3-D.

## Coverage

Terra innovation TI6 — RockFace Terra 1.23.0.
