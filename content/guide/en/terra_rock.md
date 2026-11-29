# RockFace Terra: rotary and mixed borings

## What it is for

Log the rock part of a boring: the **execution intervals** that make it SP, SM or SR, the **runs** with their
recovery and RQD, the **classification intervals** with fracturing, IQR and the classes of alteration and coherence,
the **discontinuities**, the **photographs of the core boxes** and the **water-loss test** (Lugeon); then print the
SR or SM log with all of it beside the SPT.

## Before you start

A boring in a site (see *RockFace Terra: sites, holes, layers and water levels*). An SPT boring that reached refusal
can go on in rock: the review of the tab **SPT and log** asks for it.

## Step by step

1. Choose the boring and open the tab **Rock**. To go on from an SPT refusal, click **Continue in rock…** and give
   the final depth: the execution becomes percussion then rotary and the boring becomes SM.
2. **Runs**: type the execution intervals (percussion, wash, rotary, destructive, auger) and one row per run — from,
   to, recovered length, the pieces in centimetres, the diameter and the box. Recovery, its class R1–R3 and RQD appear
   as you type. **Save intervals and runs**.
3. **Classification**: one row per homogeneous interval of at least 0.5 m with the fractures counted (and whether
   all or only the natural ones). Fractures per metre, F, IQR and Q are computed; the column *Suggested A/C* proposes
   an alteration and a coherence — **Use the suggestions where empty** copies them, and you correct them before
   **Save the classification**.
4. **Discontinuities**: depth, kind, dip, dip direction (oriented cores), walls D1–D5, infill and its thickness,
   surface. The dip class H, SH, I or SV is written for you.
5. **Core boxes**: add a photograph per box with its interval; **Photographs as PDF…** prints four per sheet.
   **Read the photos (AI)…** reads the runs' recovery, pieces, RQD and fractures from the photographs, for you to
   accept (see *AI on core boxes, borehole images and scanned logs*).
6. **Water loss (Lugeon)**: the packer depth, the bottom of the tested length, the gauge height and the water level,
   then the gauge pressure and the flow of each stage; **Compute** gives the effective heads, the specific losses,
   the Lugeon values, the behaviour of the stages, the adopted value, K and the class H1–H5; **Save the test**.
7. In the tab **SPT and log**, **Log as PDF…** or **Log as DXF…** now draws the rotary columns too.

## Options

| Field | What it changes |
|---|---|
| Counted | All the fractures, or only the natural ones (written with the interval) |
| F table | The standard sheet (F1 0–1, F2 2–5, F3 6–10, F4 11–20, F5 > 20 per metre) or the tables of Camargo 1978, Silva 1977 and IPT 1997 (from a script) |
| Source of a discontinuity | core (the log) or televiewer (see *RockFace Terra: the borehole televiewer*) |

## How it works

* **Recovery** = recovered ÷ drilled; R1 above 95 %, R2 75–95 %, R3 under 75 %. Below 75 % neither IQR nor
  fracturing is computed (ABGE 109).
* **RQD** (Deere 1964) = the pieces of at least 10 cm ÷ the run; **IQR** = the same pieces ÷ the classification
  interval, the runs that cross it counted by their overlap; Q1 90–100, Q2 75–89, Q3 50–74, Q4 25–49, Q5 0–24.
* **Fracturing** = fractures ÷ length, rounded, in intervals of at least 0.5 m.
* **Suggested classes**: good recovery, IQR ≥ 75 and up to 5 fractures per metre → A1/C1; IQR ≥ 50 and up to 10 →
  A2/C2; otherwise, or under 75 % recovery, A3/C3. They are suggestions only.
* **Dip classes**: H under 10°, SH 10–20°, I 20–70°, SV 70° and more (an editable table).
* **Inclined holes**: elevations from depth × cos(inclination); the log notes the inclination and its direction; an
  oriented core's α and β give the true dip and direction.
* **Lugeon** (ABGE 108): Ce = H/10 + gauge − losses; PE = (Q/L)/Ce; 1 Lugeon = PE × 10; K ≈ 1.3·10⁻⁵ cm/s per
  Lugeon; H1 under 0.1, H2 to 1, H3 to 5, H4 to 10, H5 above. Behaviours after Houlsby (1976): laminar, turbulent,
  dilation, wash-out, void filling.

## From a script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.continue_in_rock("SP-04", 18.0)                          # "SM"
s.set_runs("SM-02", [{"top_m": 15.1, "base_m": 16.6, "recovered_m": 1.4, "pieces_cm": [12, 30, 8, 45, 25]}])
s.runs("SM-02")[0]["rqd"]
s.set_rock_intervals("SM-02", [{"top_m": 15.1, "base_m": 18.3, "fractures": 47, "alteration": "A3", "coherence": "C3"}])
s.rock_classes("SM-02")                                     # recovery, per_m, f, iqr, q, suggestions
s.set_lugeon("SM-02", 18.0, 21.0, [(1, 2), (3, 6), (6, 12), (3, 6), (1, 2)], water_depth_m=0.5)
rf.rqd(1.5, 1.45, [12, 8, 30, 25, 9, 40, 21]); rf.lugeon([(1, 2), (3, 6), (6, 12), (3, 6), (1, 2)], 3.0, 10.0)
```

## Limits and common problems

* The head losses of a Lugeon stage are typed (measured or estimated); RockFace does not estimate them.
* A piece of 9.9 cm does not count in RQD and one of 10 cm does: type the lengths as measured.

## Coverage

COVERAGE E8 (the hole code from the execution intervals), E9 (recovery, RQD, fracturing and IQR, the runs prorated),
E10 (the classes of ABGE 109 suggested), E11 (discontinuities), E13 (inclined holes), E14 (core-box photographs),
E15 (continue in rock after the refusal), E19 (the SR and SM log in PDF and DXF), EF4 (RQD, IQR and recovery), EF16
(Lugeon) — RockFace Terra 1.7.0.
