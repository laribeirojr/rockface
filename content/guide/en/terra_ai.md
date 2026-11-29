# RockFace Terra: AI on core boxes, borehole images and scanned logs

## What it is for

Reading a box of core, picking the planes on a televiewer image or marking the layers of an old paper log takes
hours, and it is the same work hole after hole. Three assistants do the first pass and leave the decision to you:
each proposal comes with its confidence, the sure ones ticked, the doubtful ones shown but not ticked. What you
accept is written; what you tick and untick teaches the site's assistant, so it fits your photographs and images.

## Before you start

* **Core boxes**: one photograph per box with its interval (**Rock → Core boxes**), the core laid in channels, the
  top row first and left to right, on a box of a colour different from the core. The logged runs that the photos
  cover are read; the parts of a box outside every logged run are read as runs of their own.
* **Borehole images**: the wall picture of the hole (**Rock → Televiewer**), the left edge at north. A deviated hole
  uses its survey; an inclined straight hole, its inclination and azimuth.
* **Scanned logs**: a scanned-log column in the *Log designer*, registered at its depths.
* Everything runs on the computer's processor in seconds; no graphics card and no internet are needed.

## Step by step

1. **Rock → Core boxes → Read the photos (AI)…**
   * The upper table has one row per run: recovery, RQD and fractures per metre read from the photos, beside the
     values logged, and the confidence.
   * Click a run: the lower table lists its breaks and the photo shows them, green when used, amber when left out.
     Tick or untick a break and the run's values are recomputed.
   * Tick the runs to keep and click **Accept the ticked**: the runs get the recovered length and the pieces, and
     the breaks become discontinuities of the source *photo*.
2. **Rock → Televiewer → Propose sinusoids (AI)…**
   * Each proposed plane has its depth, kind (fracture: a dark trace; bedding or contact: a step of brightness), the
     apparent dip and direction on the image, the **true** dip and dip direction, and the confidence.
   * The image shows the ticked ones in green and the others dashed in amber. **Accept the ticked** adds them to the
     televiewer discontinuities.
3. **Log designer → a scanned-log column → Pick layer marks… → Propose the marks (AI)**: marks named "?" where the
   column changes colour or texture or a line crosses it; double-click a mark in the list to remove it, click the
   picture to add one, and rename them before **OK**.
4. **Learn from my choices (this site)**, ticked by default: the breaks and planes you kept and refused are stored
   with the site and the assistant's weights are fitted again. Each site learns on its own.

## How it works

* **Breaks**: the core is told from the box by colour (the box is read on the photo's border). Along each channel,
  every pixel is compared with the median of its row: a fracture is a thin dark trace that crosses nearly the whole
  core, also when oblique; a pit or a vein that crosses only part of it is not. The share of the core crossed and its
  darkness give the confidence. Where core is missing, the box shows: that is lost core.
* **RQD** is the sum of the pieces of 10 cm or more over the run's length (Deere 1964); a run's limits cut the
  pieces. Recovery is the core present over the run's length.
* **Planes**: the trace of a plane on the wall is a sinusoid, z(θ) = z0 + A·cos(θ − φ). The image is stacked along
  every candidate sinusoid; where one stands out from the image's own noise a plane is proposed, then refined by a
  least-squares fit to the darkest (or sharpest) pixel of each column. The apparent dip is atan(2A / diameter).
* **True attitude**: the plane's pole is turned from the hole's frame (its axis and the north, or the high side,
  around it) to the geographic one with the hole's inclination and azimuth at that depth. In a vertical hole the
  apparent and true attitudes are the same.
* **Marks**: the colour and texture of the rows above and below each row are compared; a change, or a dark line
  across the column, makes a mark.
* **Learning**: the confidence is a logistic function of the features of each proposal. The site's choices fit new
  weights, shrunk toward the defaults when there are few, so a handful of choices cannot undo them.

## What was checked

On synthetic photos, images and scans whose truth is known (in the program: `rf.terra_coreai.evaluate`):

| Assistant | Result |
|---|---|
| Breaks on box photos (20 boxes) | precision 0.99, recall 0.99; RQD within 0.2 points (median), 2.2 points (90 %) |
| Faint fractures (contrast 60 %, 20 boxes) | recall 0.74 with the default weights, 0.85 after six boxes of choices; RQD within 3.5 and then 2.4 points (median) |
| Planes on images (6 images, 48 planes) | all found, none false; dip within 0.15° (median), direction within 0.6° |
| Marks on scanned logs (10 scans, 44 contacts) | precision and recall 0.98 |

These are synthetic: on real photographs and images the assistants start from these weights and get better with
your choices.

## From a script

```python
from PIL import Image
s = prj.terra_example()
A = rf.terra_coreai
rgb, truth = A.synthetic_box(1, top=15.13)             # an ILLUSTRATIVE box photo with its truth
Image.fromarray(rgb).save("box1.png")
s.set_box_photos("SM-02", [{"box": "1", "top_m": 15.13, "base_m": 18.13, "path": "box1.png"}])
props = s.runs_from_photos("SM-02")
for p in props:
    print(p["top_m"], p["base_m"], p["recovery"], p["rqd"], p["logged"])
s.apply_runs_from_photos("SM-02", props)
img, _truth = A.synthetic_image(2, top=8.0, base=12.0)  # an ILLUSTRATIVE wall picture
Image.fromarray(img).save("wall.png")
s.televiewer_image("SM-02", "wall.png", 8.0, 12.0, 96.0)
planes = s.planes_from_image("SM-02")
s.apply_planes("SM-02", [p for p in planes if p["use"]], all_proposals=planes)
print(rf.true_attitude(40, 200, 35, 70))                # apparent → true in a hole at 35° toward 070°
```

## Limits and common problems

* Mechanical breaks (made by drilling or handling) and natural fractures look alike on a photo: untick the ones you
  know are mechanical. RQD from the photos is a first reading, not a replacement for the log.
* A box whose colour is close to the core's, wet core with reflections or strong shadows make the core harder to
  find; photograph the boxes flat, in even light.
* Images: the left edge must be north (or the high side, in a script). Very steep planes (above 80°) are not
  proposed.
* The scanned-log marks find changes of colour, texture and lines, not the meaning of the layers: name them.

## Coverage

Terra innovation TI4 — RockFace Terra 1.21.0.
