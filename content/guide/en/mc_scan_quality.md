# MC → Scan: non-local means, ring artifacts and image quality

## What it is for

Three tools for a reconstructed micro-CT volume: clean the noise with the **non-local means filter** while keeping
edges and fine texture, remove the **ring artifacts** that a detector leaves around the rotation centre, and measure
the **quality of the image** — its noise (SNR), how well two phases can be told apart (CNR), the beam hardening
(cupping) and the spatial resolution (MTF) — so scans made with different settings can be compared.

## Before you start

A sample with a micro-CT volume (MC → Import). For the image quality, a segmentation of the same size with one
segment per material of the scan (MC → Segmentation, or painted).

## Step by step

1. Open the volume and go to **MC → Scan**.
2. **Non-local means filter**: choose the **Mode** — *3D (whole volume)* or *2D (slice by slice)* —, keep
   **Estimate** ticked so the noise σ is measured on the volume (or untick it and type σ), set the **Strength**,
   and **Apply**. A new volume is made; the σ used is shown and kept in its history.
3. **Ring artifacts**: click **Centre of the plug** (or type one or more centres as `cy, cx; cy, cx` in voxels),
   choose the **Median along the radius**, if needed the **Smallest** and **Largest radius** and the **Background
   below** value, then **Preview this slice** — the slice before and after appear side by side, with the largest
   correction. **Apply** corrects every axial slice into a new volume.
4. **Image quality**: choose the **Segmentation**; tick the segments whose **SNR** you want; choose the two phases of
   the **CNR**, the region of the **Cupping** (*All segments* for the whole sample, or one segment) and the two sides
   of an edge for the **MTF** (they must touch, e.g. the sample and the air around it); **Measure**. A row joins the
   table; the plot shows the MTF (or the radial profile). **Export CSV** saves the table; **Clear the table** empties
   it.

## Options

| Field | What it changes |
|---|---|
| Mode | 3D compares 3D patches in the whole volume; 2D filters each axial slice on its own (faster, less smoothing across slices) |
| Strength (× noise σ) | The filter parameter h as a multiple of σ: about 0.45–0.6 in 3D and 0.6–0.8 in 2D; larger smooths more |
| Noise σ / Estimate | σ of the noise, measured from the finest wavelet details of a central box, or typed |
| Patch size, Search distance | The size of the patches compared and how far around a voxel they are searched (5 and 6 voxels) |
| Fast mode | The fast algorithm of the filter (same result up to a small fraction of the noise) |
| Centres (voxels) | One or more rotation centres; empty or "auto" = the centre of the plug's cylinder |
| Median along the radius | The width (voxels) over which the slow radial trend is kept: wider removes wider rings |
| Smallest / Largest radius, Taper | Only radii in the range are corrected, the correction fading in over the taper |
| Background below | Grey values below it (the air around a plug) stay out of the ring medians |
| SNR of | Mean / standard deviation of the grey values of each ticked segment |
| CNR between | \|mean A − mean B\| / √(σA² + σB²) |
| Cupping of | (mean at the edge − mean at the centre) / mean at the edge × 100, on the radial profile around the axis of the region; centre: up to 20 % of the radius; edge: 80–95 % |
| MTF across the edge | Side A and side B of an edge that touch |
| Edge band (voxels) | Half-width of the band around the edge used for the MTF: at least four times the blur expected |

## How it works

* **Non-local means** (Buades, Coll & Morel 2005; fast mode of Darbon et al. 2008): each voxel becomes the mean of
  the voxels whose neighbourhood looks like its own, weighted by how alike they are. The noise σ is the median
  absolute value of the finest diagonal Haar detail coefficients / 0.6745 (Donoho & Johnstone 1994). The filter is
  scikit-image's, run on blocks of slices with the margin it needs, so any volume gives the same result as one call
  on the whole array.
* **Rings** (Sijbers & Postnov 2004): around a centre, the polar image's median along the angle gives one value per
  radius; its slow trend (a median along the radius) is the real sample, the rest is the ring bias, subtracted from
  each pixel at its own radius — the image itself is never resampled, so the texture is not blurred.
* **Cupping** (Brooks & Di Chiro 1976): the mean grey value against the distance to the axis of the region (parallel
  to z, through its centroid).
* **MTF** (edge method, ISO 12233; Cunningham & Fenster 1987): on evenly spaced axial slices the interface is the
  sub-voxel contour of side A smoothed by one voxel; every voxel of the band gives its signed distance to the contour
  (negative in A) and its grey value; their mean by distance (bins of a tenth of a voxel) is the edge spread function;
  its derivative, of unit area, is the line spread function (its FWHM); the magnitude of its Fourier transform is the
  MTF. The detail resolvable at 50 % and 10 % is 1/(2f) at the frequencies where the MTF falls to 0.5 and 0.1. Tested
  on blurred tubes: f50 within 4 % and the FWHM within 8 % of the exact Gaussian values.

## From a script

```python
v = prj.volume("plug")
clean = v.nlm(mode="3d", strength=0.55)               # σ estimated; v.nlm(mode="2d", sigma=12.0)
p = v.rings_preview(120, centers=[(512, 498)])        # before, after, profiles
rings_off = v.remove_rings(centers=None, median_size=17, radius_range=(20, None))
row = v.quality("plug segmentation", snr=[1, 2], cnr=(1, 2), cupping="all", mtf=(1, 3))
row.resolvable_50_um, row.lsf_fwhm_um, row.cupping_pct, row.failed
v.quality_csv("quality.csv")
```

## Limits and common problems

* The non-local means of a large volume in 3D takes long; try the 2D mode or a crop first.
* Not every radial pattern is a ring: a fan of thin lines from one point (a "zinger" of a defective detector pixel)
  is not constant along the radius and cannot be removed after reconstruction — it must be treated in the
  projections.
* The MTF works best for an edge roughly parallel to z (the wall of a tube); a horizontal interface is cut obliquely
  by the axial slices and looks blurrier than it is. A metric that cannot be computed (two segments that do not touch)
  is reported without stopping the others.
* Use homogeneous segments, away from interfaces, for the SNR; and the whole cross-section of the sample for the
  cupping.

## Coverage

GV29 (non-local means), GV30 (ring artifacts), GV31 (image quality metrics) — the functions of GeoSlicer 2.10.0.
