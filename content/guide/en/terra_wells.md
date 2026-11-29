# RockFace Terra: monitoring wells, water levels and the potentiometric map

## What it is for

Record how a **monitoring well**, **piezometer**, **vapour well** or **supply well** was built, check the construction
against the hole and its water levels, draw the **construction profile** beside the boring's layers (PDF and DXF), and
make the well's **report** with its location map and photographs. With the readings of every campaign, see the
**water levels** in a table and as **hydrographs**, and draw the **potentiometric map** of a campaign — the
equipotential lines and the flow direction — in PDF (A4 or A3) or in DXF with UTM coordinates.

## Before you start

A site with wells (kind PM, PZ, PMV or PP) and their layers. For the levels and the map, water-level readings with a
**campaign** (Hole tab or an AGS/CSV import); the map needs at least three wells read in the campaign.

## Step by step

1. Choose the well in the list and open the tab **Wells → Construction**.
2. Fill the diameters of the bore and of the casing, the slot, the pre-filter grain, the stick-up above the ground,
   the depth of the surface seal and the drilling method.
3. In the table, give the top and the bottom (m below the ground) of each part that was built: blank casing (a
   negative top is the stick-up), screen, sump, pre-filter, bentonite, grout, the sampling tip of a vapour well, a
   fine pre-filter or a transition sand. Leave a row empty when the part is not there.
4. **Save**. The box below lists the checks; the drawing on the right is redrawn.
5. **Drawing (PDF)…** or **Drawing (DXF)…** writes the construction profile; **Photographs…** keeps pictures of the
   well; **Report (PDF)…** writes the drawing and a sheet with the location map, the coordinates, the checks and up to
   four photographs.
6. **Water levels**: one row per well, one column per campaign with the head (m) and, in brackets, the depth of the
   water below the ground. **Hydrographs (PDF)…** draws the heads against time with the table.
7. **Potentiometric map**: choose the campaign, the contour interval (empty for an automatic one), the interpolation
   and the paper, then **Draw**; **Map (PDF)…** or **Map (DXF)…** writes it. **Kriging** (1.22.0) fits a variogram
   to the heads, with a linear trend where they show one, and **Show → The error map** draws the kriging standard
   deviation instead of the heads (see *RockFace Terra: the 3-D model with uncertainty*).

## Options

| Field | What it changes |
|---|---|
| Contour interval | The spacing of the equipotential lines (m of head); empty: about eight lines over the range, rounded to 1, 2, 2.5 or 5 × 10ⁿ |
| Interpolation | Linear on the triangles between the wells, or inverse distance (power 2); both only inside the wells' hull |
| Paper | A4 or A3 landscape |

## How it works

* **Checks**: the screen inside the hole and reaching the water levels read (for a monitoring well), the pre-filter
  around the whole screen, the bentonite above the pre-filter without overlapping it, the surface seal, the sump below
  the screen, the casing narrower than the bore, the sampling tip of a vapour well. A casing other than 50 mm or a slot
  other than 0.50 mm is shown as information: NBR 15495-1 (2007) names that standard material, but the drawing follows
  what was built.
* **Drawing**: the boring log's frame, header, depth scale and layers, with the well drawn to scale in the middle
  column (stick-up, seal, grout, bentonite, pre-filter, casing, slotted screen, sump) and the water levels of the
  campaigns. The DXF keeps every element on its own layer (WELL, WELL_FILL, SCREEN, WATER…).
* **Head** = elevation of the ground − depth of the water below the ground; a reading from the top of the casing is
  turned into a depth below the ground with the stick-up.
* **Map**: the heads are interpolated on a 120 × 120 grid; the contour lines come from the grid (marching squares)
  and are cut where they would leave the wells' hull; the arrows point down the gradient (−∇h). The DXF is in the
  site's UTM metres, so it lays over the site plan.

## From a script

```python
s = prj.terra_site("ILLUSTRATIVE Terra site 11")
s.set_well_construction("PM-03", screen={"top_m": 0.8, "bottom_m": 5.5}, slot_mm=0.5)
print(s.well_checks("PM-03"))
s.well_drawing("PM-03", "PM-03.dxf"); s.well_report("PM-03", "PM-03.pdf")
tab = s.monitoring(); s.hydrographs("levels.pdf")
pm = s.potentiometric(tab["campaigns"][0], interval=0.5)
s.potentiometric_map(tab["campaigns"][0], "map.pdf", paper="A3"); s.potentiometric_map(tab["campaigns"][0], "map.dxf")
```

## Limits and common problems

* "A potentiometric map needs at least three wells read in the campaign": read more wells, or choose another campaign.
* The map does not extrapolate: outside the triangle hull of the wells there are no lines. Add wells at the edges of
  the area you want to map.
* A flowing (artesian) well read without a pressure has no head and is left out of the map.
* Wells screened in different aquifers should not go on the same map: choose the wells by kind (PM, PZ) and campaign.

## Coverage

COVERAGE E23 (construction of monitoring wells and piezometers), E24 (vapour wells), E25 (the construction drawing,
PDF and DXF), E26 (the well report with photographs and location map), GL3 (water levels by campaign, hydrographs and
the potentiometric map) — RockFace Terra 1.8.0.
