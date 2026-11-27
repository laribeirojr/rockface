# RockFace Terra: the field sheet and the boring calculators

## What it is for

Print the **SPT field sheet** for the driller and its **spreadsheet**, read the filled spreadsheet back into the
boring, and work out on the spot what a boring needs: the **minimum number of borings** of NBR 8036, the **compactness
or consistency** of an N_SPT, the **elevations** of layers and water levels from the collar, and the **washing
advance test**.

## Before you start

Nothing for the calculators. For a sheet with the hole's name and depth, choose the boring first.

## Step by step

1. **SPT and log → Blank field sheet…** writes an A4 PDF with the header (site, client, hole, coordinates,
   elevation, dates, driller, method), one row per metre with the three segments (blows and centimetres), the
   self-weight penetration, the casing, the material and remarks, and the water-level table.
2. **Field spreadsheet…** writes the same rows as Excel (XLSX) or CSV with the columns `depth_m`, `b1`, `p1`, `b2`,
   `p2`, `b3`, `p3`, `self_weight_cm`, `casing_m`, `material`, `remarks`.
3. After the field work, **Read a filled spreadsheet…** enters every row with blows as the SPT of its depth. Rows
   with no blows are skipped; a row that breaks the rules is skipped with its line number and the reason.
4. Open the tab **Calculators** and fill the box you need; **Compute** writes the answer under it.

## Options

| Calculator | Fields |
|---|---|
| Minimum number of borings (NBR 8036) | The built projection in m²; or, with no plan yet, the lot's length and width |
| Compactness and consistency | N_SPT; sands and sandy silts, or clays and clayey silts |
| Elevations | The collar elevation, the depths, the inclination of the hole from the vertical |
| Washing advance test | The advance in each 10 minutes, in cm |

## How it works

* **NBR 8036**: one boring per 200 m² of built projection up to 1 200 m²; one more per 400 m² beyond that up to
  2 400 m²; at least two up to 200 m² and three up to 400 m²; above 2 400 m² the count for 2 400 m² is shown and the
  norm's particular plan is asked for. With no plan, a grid with at most 100 m between borings over the lot, at least
  three.
* **States**: the classes of NBR 6484:2020, annex A — loose up to 4, slightly dense 5–8, medium dense 9–18, dense
  19–40, very dense above 40; very soft up to 2, soft 3–5, medium 6–10, stiff 11–19, very stiff 20–30, hard above 30.
* **Elevations**: collar − depth × cos(inclination).
* **Washing**: impenetrable when the advance is under 5 cm in each of three 10-minute periods in a row; classes L1
  (under 2 cm), L2 (2–10 cm) and L3 (over 10 cm) per period (ABGE 103 and 109).

## From a script

```python
rf.min_borings(900)                    # {"n": 5, "rule": "…", "plan_needed": False}
rf.min_borings(length_m=250, width_m=120)
rf.spt_state(12, "clay")               # "Stiff"
rf.terra.spt.elevations(24.5, [1.25, 7.4], inclination_deg=0)
rf.terra.spt.washing_impenetrable([6, 4, 3, 2])
s.field_sheet("sheet.pdf", "SP-21", 20); s.field_sheet("sheet.xlsx", "SP-21", 20)
s.read_field_sheet("SP-21", "filled.xlsx")   # {"spt": n, "skipped": [(row, reason)]}
```

## Limits and common problems

* The depth rule of NBR 8036 is not in the calculator: the depth of each boring is set by the stopping criterion of
  the boring (see *RockFace Terra: the SPT and the boring log*).
* The spreadsheet must keep its column names; a decimal comma or point both work.

## Coverage

COVERAGE EF1 (minimum number of borings, NBR 8036), EF3 (compactness and consistency, NBR 6484), EF5 and E32 (the
field sheet and its spreadsheet), EF6 (elevations of layers and water level) — RockFace Terra 1.6.0.
