# RockFace Terra: the SPT and the boring log

## What it is for

Enter the **SPT** of a percussion boring metre by metre as the driller wrote it — the blows of each 15 cm segment,
the penetration under the hammer's own weight, the fraction of an interrupted segment —, get **N_SPT** and the two
resistance curves, check the boring against the **stopping criterion**, review it in the office with the list of
**pending items**, and print the **boring log** as PDF or DXF with your company's identity.

## Before you start

A site with a percussion (SP) or mixed (SM) boring, its layers and its water levels (see *RockFace Terra: sites,
holes, layers and water levels*). For the log, give the company once: **SPT and log → Company…** (name, address,
phone, e-mail, the person responsible with the professional registry, and a logo picture).

## Step by step

1. Choose the boring in the list or on the map and open the tab **SPT and log**.
2. Fill the header of the boring: **Method**, **Diameter (mm)**, **Final casing (m)** and, if the boring did not end
   by the norm's criterion, the **Reason for the end**.
3. Click **Add the metres**: one row per metre from 1 m to the final depth. In each row type the blows of the 1st,
   2nd and 3rd segments; the centimetres stay 15 unless the segment was shorter. The columns *As written* and *N_SPT*
   follow what you type: "9" for 2 + 4 + 5 blows, "30/8" when 30 blows drove only 8 cm, "P/45" for 45 cm under the
   hammer's weight. A question mark shows an entry that breaks the rules; its tooltip says which.
4. **Save the SPTs**. Each depth gets its sample, "Am 01 (1,00–1,45)".
5. **Review**: the box *Pending items* says whether the stopping criterion was met and lists what is missing — a
   metre without its SPT, an SPT with no layer or sample, a layer with no material or state, a state that the N
   contradicts, no water level nor "dry hole", no reason for an early end.
6. **Fill the states**: the compactness or consistency of each layer from its N, where none is written. Correct what
   needs correcting in the tab **Hole**, then **Mark as reviewed**.
7. Choose the layout of the log — **20 m per A4 sheet** or **1:100** —, the **SPT curves** and the **Language of the
   log**, look at the preview, and click **Log as PDF…** or **Log as DXF…**; **Logs of every boring…** writes one
   file per SP and SM of the site.

## Options

| Field | What it changes |
|---|---|
| Stopping criterion | NBR 6484:2020 (5.2.4.2) by default; three options from contracts: 5 m with N > 40 or more than 10 m with N > 30; 3 m with N > 15; 15 m, then 5 m with N > 15 |
| Metres per sheet | 20 m per A4 sheet, sheets added as needed; or 1:100 (18 m per A4 sheet) |
| SPT curves | The initial 30 cm dashed and the final 30 cm (N_SPT) solid (ABGE 109), or N_SPT only |
| Language of the log | English, Spanish or Portuguese, whatever the language of the program |

## How it works

* **N_SPT** is the sum of the blows of the 2nd and 3rd segments (NBR 6484:2020). The driving is interrupted at more
  than 30 blows in a segment or at 5 blows with no advance; the log writes the fraction of that segment and the
  curve point goes to the right edge. Penetration under the hammer's weight counts as segments of no blows.
* **Stopping criterion** (NBR 6484:2020, 5.2.4.2, when the client gave none): 10 m in a row with N ≥ 25, 8 m with
  N ≥ 30 or 6 m with N ≥ 35. An interruption counts as above every limit.
* **States** (NBR 6484:2020, annex A): sands and sandy silts by compactness, clays and clayey silts by consistency,
  from the median N of the SPTs inside the layer.
* **The log** carries what ABGE 103 asks of the individual profile: company, client, site, hole, location, method
  and diameter, collar elevation, SIRGAS 2000 / UTM and latitude–longitude, dates, the water-level table with the
  casing, the blows per segment, N_SPT, the samples, the profile with its hatches, the description with origin, colour
  and state, the reason for the end and the person responsible with the registry. The hatches are RockFace's own.
* **DXF**: AutoCAD R12, in millimetres, every element on its own layer (FRAME, TEXT, GRID, HATCH, PROFILE, CONTACT,
  SAMPLES, BLOWS, CURVE_N, CURVE_N0, WATER); the sheets side by side.

## From a script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.set_spt("SP-01", 1.0, text="2/15 4/15 5/15")     # or blows=[2, 4, 5]
s.set_spt("SP-01", 11.0, text="12/15 30/8")        # interrupted
s.spt("SP-01")[0]["n"]                             # 9
s.stopping("SP-01")                                # {"reached": …, "depth_m": …, "rule": …}
s.pending("SP-01"); s.fill_states("SP-01")
prj.set_terra_company(name="ILLUSTRATIVE Ltda.", responsible="Eng. ILLUSTRATIVE", registry="CREA 000000/D")
s.write_log("SP-01", "SP-01.pdf", lang="pt")       # or .dxf; metres_per_sheet=18, curves="nspt"
s.write_logs("logs", fmt="pdf")
```

## Limits and common problems

* The rock part of a mixed or rotary boring (runs, recovery, RQD, classes of ABGE 109) is entered on the **Rock** tab
  (*RockFace Terra: rotary and mixed borings*); the SM or SR log shows it beside the SPT.
* The hatches follow the usual conventions of geological drawing; NBR 13441 is not public and is not reproduced.
* A logo is drawn in the PDF only; the DXF leaves room for it.

## Coverage

COVERAGE E3 (field entry metre by metre), E4 (office review and pending items), E5 (N_SPT and the two curves), E6 (the
SPT log, 20 m per sheet), E7 (the logs as DXF), E29 (the company's identity), G20 (reports with their header and in
three languages) — RockFace Terra 1.6.0.
