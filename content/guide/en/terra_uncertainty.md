# RockFace Terra: how sure each measurement is

## What it is for

Every number of a boring carries an error, and every line between two borings is a guess. This tab shows both:

* the **interval of each measurement**: the N of every SPT, the recovery, the fractures per metre and the RQD of
  every run, and the fractures per metre and F class of every rock interval;
* the **probable range of each contact**: where the base of each layer may really be;
* the **probability of each unit** at each point of a geological section, instead of a single line: the most
  probable unit, how sure it is, and the P10, P50 and P90 of every contact.

The intervals were checked against an invented site whose truth is known: the 90 % intervals hold the true value
about 90 % of the time.

## Before you start

A site with borings: SPT and their layers for the intervals, runs with their pieces for the rock, and a geological
section (the **Sections** tab) for the probability along it.

## Step by step

1. Open the **Uncertainty** tab. Under **Settings of the site** choose:
   * **Level**: 80, 90, 95 or 99 % (90 % by default);
   * **SPT COV**: the error of the test as a coefficient of variation (0.15 by default);
   * **Contact ±**: the precision with which the logged depth of a contact is known (0.10 m by default);
   * **Contacts from**: *the samples* (the contact lies between the samples that bracket it), *the log* (the logged
     depth ± the precision) or *automatic* (the samples where the SPT was run, the log below);
   * **Run tolerance**: the reading error of the run and the recovered length (2 cm by default);
   * **Realizations** of the section (200 by default).

   Click **Apply**. The settings are kept with the site.
2. **Borings**: choose a boring. Four tables show the SPT, the runs, the rock intervals and the contacts with their
   intervals. **Intervals sheet…** writes a sheet (PDF or DXF) with the N bars, the RQD intervals and the contacts;
   **Intervals CSV…** writes the four tables.
3. **Section**: choose a section and click **Compute**. The picture shows the most probable unit at each point,
   paler where it is less sure, the P50 of each contact as a line and the P10 and P90 as dashes. Choose a unit in the
   list beside it to see the probability of that unit alone.
4. **Probability sheet…** writes the sheet (A3, PDF or DXF); **Probability CSV…** writes, for each point of the
   grid, the probability of every unit and the most probable one.

## How it works

* **SPT**: the count is rounded to a blow (±½) and the test itself errs by a log-normal factor with the chosen COV.
  A refusal gives only a lower bound; penetration under the hammer's weight gives an upper bound.
* **Fractures per metre**: the pieces of the run less one, as the count of a Poisson process, with the Jeffreys
  interval. The **F class** is read at both ends.
* **RQD**: the expected RQD of a rock with fractures at the two ends of that interval, with the run's recovery
  (simulated; for a full run it agrees with Priest and Hudson's formula). The RQD measured in one run can fall
  outside: the interval is for the rock, not for the one core.
* **Recovery**: the recovered length and the run length, each ± the tolerance.
* **Contacts**: between the samples that bracket them (any point between them, plus the precision), or the logged
  depth ± the precision.
* **The section**: at each boring the contact is drawn from its range; between borings it wanders as a Brownian
  bridge whose spread per metre is estimated from the borings themselves; projected borings carry the error of
  their offset. Contacts never cross. Each realization assigns a unit to each point of the grid; their share is the
  probability. The same seed gives the same result.

## From a script

```python
s = prj.terra_example()
s.set_uncertainty(level=0.90, spt_cov=0.15, contact_method="auto")
s.spt_intervals("SP-03")              # [{top_m, report, n, low, high, kind}]
s.run_intervals("SM-01")              # recovery, fractures per metre and RQD with their intervals
s.rock_interval_ranges("SM-01")       # fractures per metre and F class
s.contact_ranges("SP-03")             # [{upper, lower, depth, low, high, method}]
sec = s.sections()[0]["name"]
r = s.section_probability(sec)     # prob (units, distance, elevation), best, p_best, quantiles
s.write_section_probability(sec, "probability.pdf", unit="SR")
s.write_hole_intervals("SM-01", "SM-01_intervals.pdf")
rf.terra_uncertainty.rate_interval(8, 1.5, 0.90)      # the Jeffreys interval of 8 fractures in 1.5 m
```

## Limits and common problems

* The intervals depend on the errors assumed. Change the COV, the precision and the tolerance to those of your team
  and equipment.
* Between far-apart borings the section is honestly unsure. A pale band means *we do not know*, not an error.
* The spread between borings is estimated from the borings of the section; with only two it falls back to a
  modest default. Give your own in a script (`bridge=`).
* A unit missing from all the borings of a section cannot appear in it.

## Coverage

Terra's innovation TI1 — RockFace Terra 1.13.0.
