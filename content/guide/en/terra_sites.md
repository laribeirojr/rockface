# RockFace Terra: sites, holes, layers and water levels

## What it is for

RockFace Terra keeps the investigation of the shallow subsurface of a site — the "obra" of a client: SPT, mixed and
rotary borings, auger holes and inspection pits, monitoring wells, piezometers and vapour wells, and the points of
field tests — with each hole's position, its layers as described, its water levels while drilling and in each
monitoring campaign, its samples and its tests. The **map of the points** shows the whole site at once; each **hole**
opens with its record and the questions a reviewer would ask. The holes can join the well register of RockFace Petro,
so samples, thin sections, logs and trajectories of the rest of the suite attach to them.

## Before you start

A project (File → New project in Petro, or any `.rockface` file). Open Terra from Petro (Home → Terra, Ctrl+Shift+T)
or on its own (`rockface terra project.rockface`). To learn, the toolbar button **ILLUSTRATIVE site** adds an invented
site of known truth: 20 SPT borings, 6 mixed borings, 8 monitoring wells and 2 piezometers, with four campaigns of
water levels.

## Step by step

1. **New site…**: the name, the client, the location, the coordinates (SIRGAS 2000 / UTM zone, EPSG 31978–31985 for
   zones 18S–25S, 31972–31976 for 18N–22N) and the vertical datum (local, Imbituba or arbitrary). **Site…** edits it.
2. **New hole**: a new SPT boring with the next free code (SP-01, SP-02…); change its kind in the tab *Hole* (SP, SM,
   SR, ST, PI, PM, PZ, PMV, PP, CPT, DPT, DMT, PMT, VT) and its code if you wish. Type its E and N (or import them, see *RockFace Terra: files,
   coordinates and backups*), the ground elevation, the final depth, the inclination from the vertical and the
   azimuth of an inclined hole, the dates and the status (planned, in progress, done, reviewed). The latitude and
   longitude below the fields are computed.
3. **Layers**: one row per layer — top and base (m below the ground, along the hole), the material, the description,
   the origin (AT fill, AL alluvium, TF fluvial terrace, CO colluvium, SR residual soil, SAP saprolite and the other
   codes of the Brazilian practice), the predominant and the subordinate texture, the colour, the compactness or
   consistency and the unit of the section.
4. **Water levels**: one row per reading — the date (and time), the kind (initial while drilling, final at the end of
   the boring, stabilised, monitoring), the depth or *Dry*, measured from the ground or from the top of a casing (with
   its height above the ground), the campaign and whether the hole is artesian (not flowing or flowing).
5. **Save the hole**. The line beside the button lists what a reviewer would ask: no position or elevation, gaps or
   overlaps between layers, a layer or a water level below the end of the hole.
6. **Map of the points**: every hole at its position, a symbol and colour per kind (circles for borings, diamonds for
   mixed and rotary, a crossed circle for wells), its code beside it, the site's boundary, the scale and the north.
   The boxes above the map show or hide each kind; the wheel zooms, dragging pans, a click opens the hole.
7. **To the well register** makes the hole a well of RockFace Petro (named "site hole"), with its latitude and
   longitude.

## Options

| Field | What it means |
|---|---|
| Kind | SP percussion (SPT), SM mixed, SR rotary, ST auger, PI inspection pit, PM monitoring well, PZ piezometer, PMV vapour monitoring well, PP supply well; CPT, DPT, DMT, PMT, VT field tests |
| Status | planned, in progress, done, reviewed |
| Inclination | Degrees from the vertical (0 = vertical); the elevation of a depth is ground − depth·cos(inclination) |
| Compactness / consistency | The classes of NBR 6484:2020, annex A — sands: loose ≤ 4, slightly dense 5–8, medium dense 9–18, dense 19–40, very dense > 40; clays: very soft ≤ 2, soft 3–5, medium 6–10, stiff 11–19, very stiff 20–30, hard > 30 |
| From | The ground, or the top of the casing with its height above the ground |
| Artesian | Not flowing (the level is read above the usual) or flowing (the water comes out: no depth) |

## How it works

* The records follow the groups of the Brazilian geotechnical data format AGS4_BR (ABGE 301/2024): the site is PROJ,
  a hole LOCA (and HORN for its inclination), a layer GEOL, a level while drilling WSTG, a monitoring reading MOND, a
  sample SAMP, an SPT ISPT — so what is typed goes out and comes back without loss.
* Positions are kept as typed (E, N and their EPSG code); latitude and longitude come from the transverse Mercator
  projection on the GRS80 ellipsoid of SIRGAS 2000 by Krüger's series (Karney 2011), the same to a few nanometres as
  the PROJ library.
* The head of a reading is the elevation of the water: ground elevation (plus the casing above it, when read from
  the casing) minus the depth, along the hole.
* Every change is written to the project's audit (who, when, what), as in the rest of RockFace; in the server mode the
  holes carry a version, so a change made on another workstation is not overwritten.
* The ILLUSTRATIVE site (`rockface.synthetic.SyntheticSite`) is invented: a plot offshore where nothing can be drilled,
  with fill, a lens of soft organic clay, a sand channel, residual soil, saprolite and gneiss with a fault, and a head
  that rises above the ground in the valley. Its SPT blows come from published correlations (Stroud 1974; Skempton
  1986; Liao & Whitman 1986; Décourt 1989) and the stopping criteria of NBR 6484:2020 (5.2.4.2: 10 m with N ≥ 25,
  8 m with N ≥ 30, 6 m with N ≥ 35); the same seed gives the same site.

## From a script

```python
s = prj.new_terra_site("ILLUSTRATIVE site", client="ILLUSTRATIVE", epsg=31983)
s.add_hole("SP-01", "SP", lat=-23.55, lon=-46.63, ground_elevation_m=760.0, final_depth_m=8.45)
s.set_layers("SP-01", [{"top_m": 0, "base_m": 2.5, "material": "Argila", "origin": "AL", "texture": "clay"},
                       {"top_m": 2.5, "base_m": 8.45, "material": "Silte arenoso", "origin": "SR"}])
s.add_reading("SP-01", "2026-03-11", 2.2, kind="final")
s.add_reading("SP-01", "2026-04-15", 3.1, campaign="C1", reference="top_of_casing", reference_height_m=0.6)
s.check(), s.readings("SP-01"), s.position("SP-01"), s.summary()
s.link_well("SP-01")
ex = prj.terra_example(seed=11)            # the ILLUSTRATIVE site of known truth
```

## Limits and common problems

* The checks are questions, not refusals: the field record is the engineer's.
* SPT logs, rotary runs, core boxes, borehole images, wells' construction drawings, the potentiometric map, sections
  and the 3D model come in the next versions of Terra (1.6.0–1.11.0); this version keeps their data (tests,
  construction) and reads and writes it in the exchange files.
* Coordinates in SAD 69 or Córrego Alegre need a datum shift: convert them to SIRGAS 2000 first.

## Coverage

COVERAGE E1 (sites and hole types), E12 (water levels with casing, dry, artesian), E27 (map of the points), G1 (project
and coordinate system), G2 (site by coordinates), G5 (boreholes and wells) — RockFace Terra 1.5.0.
