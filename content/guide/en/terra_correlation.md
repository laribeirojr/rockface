# RockFace Terra: explained correlation

## What it is for

When the layers of the holes have no units yet, or when you want to check the units you gave them, RockFace proposes
which layers of the different holes are the same unit, and says why:

* every layer gets a **proposed unit** with its **confidence** (the probability that it belongs there);
* every link has its **reasons**: the same main soil, the same origin, alike descriptions and colours, the SPT N,
  and the top and base against what the neighbouring holes predict;
* the **other possibilities** come in order, for each layer and for each hole as a whole;
* you **swap** a link by choosing another possibility, and the correlation is recalculated with your choice;
* then the units are **written to the layers**, and the section and the 3-D model use them.

On an invented site logged as a field geologist would log it (different words for the same unit, some units split
in two), the proposal found the true units much better than grouping the layers by their material's name, and its
confidence said how often it was right.

## Before you start

A geological section (the **Sections** tab) with at least two holes that have layers. Descriptions with the main and
subordinate soil, the origin and the colour, and SPT tests, help the correlation. Holes without positions are placed
by their distance along the section.

## Step by step

1. Open **Sections**, choose the section and open the **Units** tab.
2. Click **Propose the correlation…**. A window opens with:
   * the table of the layers: hole, layer, depth, description, the unit it has now, the **Proposed** unit, the
     **Confidence** (green when sure, ≥ 90 %; yellow when likely, 60–90 %; red when unsure) and the main reasons;
   * under it, for the selected layer, every reason with its weight, the other possibilities and the best
     correlations of its hole;
   * the table of the units, where **Write as** gives each one the code it will have in the layers;
   * on the right, the correlation sheet: each hole a column, the units in colour, the tie lines solid where sure,
     dashed where likely, doubled and dotted where unsure, each with its confidence.
3. To swap a link, choose another unit in the **Proposed** column, or *new unit*. The correlation is calculated
   again with your choice, and the choices you made are kept until **Release the swaps**.
4. Give the units their codes under **Write as** (for example the codes of your legend).
5. Click **Write the units to the layers**. With **Only layers without a unit**, a layer that already has a unit
   keeps it.
6. **Correlation sheet…** writes the sheet (PDF, DXF or Word); **Correlation CSV…** writes the table with the
   confidence, the alternatives and the reasons of every layer.

When the layers already have units, the window says how many of them differ from the proposal: a quick check of a
correlation made by hand.

## How it works

* **One hole at a time.** The hole with the most layers starts the column of units. Each next hole (the nearest to
  those done) is aligned to the column by dynamic programming, keeping the order of the units: links never cross.
* **What may happen in an alignment.** A layer is a unit of the column; two or three consecutive layers are one unit
  (the logger split it); one layer spans two units of the column (they were one); a unit is absent (a wedge-out, a
  lens, or below the end of the hole); a layer is a new unit.
* **The score.** Every possibility is scored by adding the weight of each piece of evidence: the same main soil or
  not (fill and rock never match a natural soil), the same subordinate soil, the same origin, the words and colours
  of the descriptions, the SPT N, and the top and base against the unit's nearest holes. The expected spread grows
  with the distance between the holes; the real distance is used, so that holes projected onto the section from
  either side are not taken as neighbours.
* **The confidence.** Summing over every possible alignment gives the probability of each assignment: the confidence
  of the link and the other possibilities in order. The best alignments of a hole are its alternative
  correlations.
* **Refinement.** When every hole is in, each is aligned again against all the others, and two units that never meet
  in a hole but are alike are joined when the holes still give them an order.

## From a script

```python
s = prj.terra_example()
sec = s.sections()[0]["name"]
r = s.propose_correlation(sec)                    # units, layers (label, p, alternatives, reasons), holes, links
for x in r["layers"]:
    print(x["code"], x["index"], x["label"], round(x["p"], 2), x["alternatives"][:2])
r = s.propose_correlation(sec, fixed={"SP-08": {0: "new"}})        # a swap: layer 1 of SP-08 is a new unit
s.apply_correlation(r, names={"U1": "AL"}, only_empty=True)
s.write_correlation(r, "correlation.pdf")         # or .dxf, .docx, .csv
rf.terra_correlation.explain(r["layers"][0]["reasons"][0], "en")
```

## Limits and common problems

* The proposal reads what the logs say. Two units described alike, at the same depth and with the same N, cannot be
  told apart; a low confidence says so.
* A unit logged in the same way and split at the same place in several holes may come out as two units: join them
  with **Write as** (the same code for both).
* Holes without layers (only cone or dilatometer profiles) are left out unless the section correlates the tests.
* Writing the units changes the layers of the holes in every section and in the 3-D model.

## Coverage

Terra's innovation TI2 — RockFace Terra 1.14.0.
