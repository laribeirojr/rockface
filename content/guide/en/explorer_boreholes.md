# RockFace Explorer: the boreholes

## What it is for

Explorer's way of asking questions — criteria, panels, a question in plain words — turned to the holes of a Terra
site: "which holes have N > 30 above 5 m?", "soft clay with N below 4", "mixed borings with rock below 12 m",
"water table shallower than 2 m", "RQD < 50". The answer is the holes, the rows that met the question and three
panels.

## Before you start

A Terra site in the project, with its holes, layers, SPT, water readings or core runs.

## Step by step

1. **Explorer → Boreholes**, and choose the **Site**.
2. Type a question and press **Ask** (English, Portuguese or Spanish). The question becomes criteria in the table
   below it, where they can be changed; the words that were not used are listed under the table.
3. Or build the criteria by hand: **Add a criterion**, then choose *of* what (the hole, a layer, an SPT, a water
   reading, a core run, a sample), the field, the operator and the value (and a second value for *between*; for *is
   one of*, values separated by commas). **Search**.
4. **The groups of criteria**: *all of them* (a hole must meet every group) or *any of them*.
5. The table lists, for each hole found, the rows that met the question (the SPT, the layer, the reading…) with their
   depth. The panels show the N against depth of the holes found (the tests that met the question marked), the kinds
   of hole and their final depths.

## How it works

* **The same row.** The criteria of one kind are met by **one** row: "N > 30 above 5 m" asks for an SPT with N > 30
  that is also above 5 m, not a hole with any N > 30 and any test above 5 m. On the ILLUSTRATIVE synthetic site,
  "N > 15 above 5 m" finds 4 holes; the loose reading would have found 26.
* **What each kind of row knows**: the hole (kind, final depth, ground elevation, status, the shallowest water, dry
  when every reading was dry, the largest N, the number of layers); the layer (top, base, thickness, material,
  origin, the two textures, colour, compactness or consistency, unit, description); the SPT (depth, N, refusal,
  elevation, and the origin, texture, state and material of the layer it was driven in); the water reading (depth,
  dry, kind, date, head); the core run (top, base, recovery, RQD); the sample.
* **The words.** The question is read by rules, in the three languages together: the N ("NSPT", "N", "golpes",
  "blows"), lengths in metres ("above 5 m" is shallower than 5 m, "below 10 m" deeper), the water, RQD and recovery,
  the final depth ("holes deeper than 15 m"), the elevation, the thickness, the materials and their adjectives
  ("clay", "clayey"), the origins (residual soil, saprolite, alluvium, colluvium, fill…), the states (soft, stiff,
  loose, dense…) and the kinds of hole (mixed borings, piezometers, monitoring wells, CPT…). Materials asked
  together with an N go on the SPT ("soft clay with N below 4" is an SPT driven in a soft clay); with a depth, on
  the layer ("rock below 12 m" is a layer of rock whose base is deeper than 12 m). No model and no service are used.

## What was checked

* 34 questions written with the rules (in the three languages) were all read into the expected criteria. 20 more,
  written afterwards and kept apart, were read right at the first try in 18 cases (90 %); the two misses ("passa de
  25", "rock with recovery below 80 %") were corrected, and the tests keep both sets.
* The same-row rule and the joining of groups by *all* or *any* are checked against the rows of the synthetic site.

## From a script

```python
s = prj.terra_example()
r = s.query_holes("which holes have N > 15 above 5 m?")
print(r.count(), r.holes)
for code in r.holes:
    print(code, [(x["depth"], x["n"]) for x in r.rows[code]["spt"]])
q, unused = s.ask_holes("argila mole com NSPT < 4")
import rockface.api as rf
q = rf.terra_query.Query([rf.terra_query.Criterion("run", "rqd", "<", 50),
                          rf.terra_query.Criterion("hole", "kind", "in", ["SM"])])
print(s.query_holes(q).holes, s.holes_dashboard(q)["rqd"])
```

## Limits and common problems

* The rules know the usual words; a question they cannot read leaves its words listed: change the criteria by hand.
* "Above" and "below" with a length are depths (above = shallower); with a number alone they are larger and smaller.
* A question about counts of tests ("at least three SPT with…") is read as one test with those values.

## Coverage

Terra innovation TI6 — RockFace Explorer 1.23.0.
