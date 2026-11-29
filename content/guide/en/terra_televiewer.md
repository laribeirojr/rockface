# RockFace Terra: the borehole televiewer

## What it is for

Bring in the **unwrapped picture of the wall** and the **structure table** of an optical or acoustic televiewer,
check every row, see each structure as its **sinusoid** on the wall and on the **virtual core**, and print the
**1:50 sheets** with the **Schmidt net** of the poles and the **rose** of the dip directions.

## Before you start

A boring whose rock part was imaged: the picture (PNG, JPEG or TIFF, the left edge north, as delivered by the
logging company) and the table of structures (CSV or tab-separated text).

## Step by step

1. Choose the boring, open **Rock → Televiewer** and click **Wall picture…**. The picture is placed over the rotary
   length of the boring.
2. Choose **Add to the televiewer structures** or **Replace the televiewer structures** and click **Structure
   table…**. The message lists the rows read and every row refused with its line and reason.
3. The preview shows the first sheet: the wall with the sinusoids in red, the virtual core and the list of
   structures with dip, direction, class and kind.
4. **Sheets 1:50 as PDF…** or **as DXF…** writes every 8 m sheet and a last sheet with the net and the rose.
5. **Propose sinusoids (AI)…** proposes the planes on the picture with their true attitude, for you to accept (see
   *AI on core boxes, borehole images and scanned logs*).

## Options

| Field | What it changes |
|---|---|
| Add / Replace | Keep the televiewer structures already read, or replace them; the core log is never touched |

## How it works

* **The table**: the columns are found by name in English, Portuguese or Spanish (depth, dip, azimuth or dip
  direction, type, aperture); comma, semicolon or tab; decimal point or comma. A row is refused when a number cannot
  be read, the depth or the dip is missing, the depth is outside the hole, the dip is outside 0–90° or the direction
  outside 0–360°.
* **Conventions** (ABGE 105 leaves them open): the left edge of the picture is north; dip from the horizontal,
  direction from north; in a vertical hole of radius r a plane at depth d dipping δ toward α cuts the wall along
  d + r·tan δ·cos(θ − α).
* **The net**: equal-area (Schmidt), lower hemisphere, poles of the planes, circles every 10°. **The rose**: the dip
  directions in 10° classes. The mean plane of the structures is written below.
* **The virtual core**: the picture wrapped on a cylinder and seen from the south, shaded toward the edges.

## From a script

```python
s.televiewer_image("SM-02", "wall.png", 15.13, 21.83, diameter_mm=76)
rep = s.import_structures("SM-02", "structures.csv", mode="replace")   # {"added": n, "refused": [(line, why)]}
s.discontinuities("SM-02", "televiewer")
s.televiewer_sheets("SM-02", "SM-02-televiewer.pdf")
rf.terra.televiewer.fit_sinusoid(azimuths, depths, 76.0)              # (depth, dip, dip direction)
rf.terra.televiewer.mean_pole(planes)
```

## Limits and common problems

* The picture is not processed (no breakout detection, no aperture from the acoustic amplitude): RockFace reads what
  the logging company delivers.
* The deviation of the hole is not corrected yet: the structures are taken as measured.

## Coverage

COVERAGE E16 (wall pictures and structure tables, the virtual core, 1:50 sheets of 8 m), E17 (rows checked, faulty
rows refused, added or replacing), E18 (sinusoids, the rose and the Schmidt net with 10° classes) — RockFace Terra
1.7.0.
