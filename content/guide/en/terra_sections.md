# RockFace Terra: geological sections and correlation

## What it is for

Draw the subsurface between the holes of a site. A section:

* runs **hole by hole** or along an **axis A–A'** with the holes projected on it;
* **correlates the units** of the layers from hole to hole, with wedge-outs and lenses;
* draws the **ground**, the **contacts**, the **limit of the investigation** and **several water levels**;
* adds **faults**, **interfaces**, **project lines**, **structures** and **texts**;
* goes on an **A3 or A4 sheet** with its title block, revisions, stake band, plan and legend;
* is written as PDF, DXF, Word or DWG, and to CAD at its true size in metres.

The section is drawn from the holes each time. A change of a layer, a water reading or the unit table redraws it.


## Before you start

A site with 2 to 20 holes, each with its ground elevation and its layers. Give the layers a **unit** (AT, AL, SR…):
the units are what the section correlates. A layer without a unit is correlated by its soil code.

Holes of cone, dilatometer, pressuremeter, dynamic probing or vane tests without layers are drawn with the profile
of their test. They are not correlated unless you ask.

The example site has two sections of known truth:

* **A–A'**, west to east across the clay lens and the fault;
* **B–B'**, south to north across the sand channel, with a cone.

## Step by step

1. Open the **Sections** tab. Click **New section…** and give it a name.
2. In **Holes and axis**:
   * tick 2 to 20 holes and put them in order with **Up** and **Down**;
   * choose **Hole by hole** (the axis passes through the holes in that order) or **Projected on the axis**;
   * for a projected section, type the axis as `x y; x y; …` in the site's coordinates (two points for a straight
     line, more for a polyline). Leave it empty to fit a straight axis through the holes;
   * a hole without coordinates gets a **typed distance** (`SP-07 85.0; …`).
3. In **Units**, the table lists the units in their stratigraphic order. Change the order with **Up** and **Down**,
   give each unit a name, a geotechnical **group**, a **soil** of the catalogue and a colour. **From the holes**
   starts the table again.
4. In **Water, lines and structures**:
   * leave **Water levels (automatic)** ticked for the borings' levels and one line per monitoring campaign, or
     type your own lines;
   * add **interfaces**: a horizontal level, the top of a unit **from the section** to be edited, or **Import…** a
     table;
   * add **faults** with their distance, dip and throw (one value, or `SAP 1; RO 2` per unit);
   * add up to 10 **project lines**, **structures** (a lens when you give a unit) and **texts**.
5. In **Sheet**, choose the paper, the scales (or the exaggeration), the stake spacing, the status, the title and
   what to show.
6. Click **Apply and redraw**. Read the **alerts** under the tabs.
7. When the section is issued, click **New revision…**. Write what changed. A **final** revision takes the
   PRELIMINARY stamp off.
8. Write the sheet as **PDF**, **DXF**, **Word** or **DWG**, or the section at its true size with **CAD at true
   size (m)**.

## Options

| Field | What it changes |
|---|---|
| Holes | Hole by hole: the distances are the lengths between the holes. Projected: the distance is the foot of the hole's perpendicular on the axis |
| Alert beyond | A projected hole farther than this from the axis is reported |
| Draw | By unit; by geotechnical group (the units of a group merged); by soil (geotechnical type) |
| Wedge-out at | Where a unit missing from the next hole ends: 0.5 = half way (a lens); 1 = at that hole (a wedge) |
| Horizontal and vertical scales | Chosen apart. "Fit the sheet" picks the largest standard scale that fits. The exaggeration is their ratio |
| Exaggeration | Gives the vertical scale from the horizontal one |
| Stake every | The spacing of the stakes in the band (20 m by default) |
| Status | Preliminary (with the stamp) or final |
| Show | Hatches, colours, water levels, SPT N, cone qc, plan, stake band, legend, inferred contacts dashed, offsets |

Line styles: **solid**, **inferred** (dashed), **limit** (dash-dot) and **project** (thick).

## How it works

* **The order of the units.** A unit above another in a hole comes first. When the holes disagree, the one with the
  smaller mean depth comes first, and an alert says so. The unit table, when you have set it, comes first.
* **The correlation.** Each hole becomes a column of contact elevations. A unit absent from a hole has no thickness
  there. Between two holes the contacts are interpolated linearly, so the order of the units is kept everywhere.
  * A unit present in one hole and absent from the next wedges out at the chosen fraction of the way.
  * The top unit thins out to the ground.
* **Holes that ended early.** A unit below the end of a hole takes the thickness of the nearest hole that crossed
  it. It is drawn only above the **limit of the investigation**, the line through the ends of the holes.
* **Faults.** The contacts below the faulted unit are interpolated on each side towards the other hole moved back
  by the throw, so the step stays at the fault. A dipping fault moves with depth.
* **Interfaces with a unit** become the top of that unit between their ends. They are kept between the contacts
  above and below, and an alert says how far they were moved.
* **The sheet.**
  * The drawing on the left, with elevations on both sides.
  * The band below: stake, distance and ground elevation at each hole.
  * The column on the right: the plan with the axis and north, the legend (each unit with γ, φ', c' and su from the
    catalogue), the revisions and the title block.
* **CAD at true size.** The section in metres: x is the distance along the axis, y the elevation. Every element is
  on its own layer.

## From a script

```python
s = prj.terra_example()
s.set_section("C-C'", holes=["SP-01", "SP-02", "SP-03"], mode="projected", axis=[[x0, y0], [x1, y1]],
              units=[{"code": "AT", "group": "Fill"}, {"code": "AL", "group": "Soft soils"}],
              faults=[{"name": "F1", "d": 120.0, "throws": {"SAP": 1.0, "RO": 2.0}}])
m = s.section_model("C-C'")              # order, contacts, regions, waters, alerts
s.section_table("C-C'")                  # per hole: distance, offset, ground, end, the top of each unit
itf = s.section_interface("C-C'", "SAP") # the top of SAP, to be edited and given back in interfaces=[…]
s.section_revision("C-C'", "First issue", final=True)
s.section_sheet("C-C'", "c.pdf")         # .pdf, .dxf, .docx or .dwg
s.section_cad("C-C'", "c_cad.dxf")       # true size, metres
rf.sections.interface_level(15.0, 0, 300)
```

## Limits and common problems

* The correlation is a suggestion from the layers. Check it, and edit the unit table, interfaces and faults: the
  geologist decides.
* Two holes at the same distance overlap. A larger horizontal scale or a typed distance separates them.
* A large exaggeration makes slopes look steep. The sheet says the exaggeration next to the scales.
* DWG needs the free ODA File Converter, as for the logs.

## Coverage

COVERAGE E20, E21, E22, G12, G13, G14, GX1, GX2, GX3, GX4, GX5 — RockFace Terra 1.10.0.
