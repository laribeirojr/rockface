# RockFace Terra: cone, dynamic probing, dilatometer, pressuremeter and vane tests

## What it is for

Enter, import and interpret the field tests beside the SPT:

* the **cone** (CPT and CPTu, with its dissipation tests);
* the **dynamic probing** (DPL, DPM, DPH, DPSH-A and DPSH-B);
* the **flat dilatometer** (DMT);
* the **Ménard pressuremeter** (PMT);
* the **field vane** (VT).

For each test you see its parameters, its sheet (PDF, DXF or Word), the soil profile it gives, and its
documentation and attachments. GEF files, AGS files and the text or spreadsheet tables of the equipment are read
directly.

## Before you start

A site with a test point. The kinds CPT, DPT, DMT, PMT and VT go under **New hole**. A boring (SP, SM) can also carry
any of these tests. For the stresses, give the depth of the water, or read a water level in the hole. Give unit
weights to the soils of the site (the **Soils** tab); without them, the cone estimates its own.

## Step by step

1. Choose the point in the list and open **Field tests → Readings and interpretation**. The test of the point's kind
   is shown; **Test** switches to another one.
2. Type the readings, or bring a file in with **Import file…**:
   * a **GEF** file of a cone (or of a boring: its layers);
   * a **CSV**, **TXT**, **.cpt**, **.dat** or **XLSX** table. The columns are recognised by their titles in six
     languages, and the units by the title ("qc (kPa)", "fs [kg/cm2]").
3. **Save**. The interpretation is recalculated, the checks are listed under it and the sheet is drawn on the
   right. Change the **Classification**, **Water depth** or **Nkt** and the results follow.
4. **Sheet (PDF)…**, **Sheet (DXF)…**, **Sheet (Word)…** and **GEF…** write the outputs.
5. Open **Soil profile**. Choose where the profile comes from and the thinnest layer, then click **Read the
   profile**. **Use as the layers** writes it as the hole's layers, marked *interpreted*. Where it overlaps an
   existing layer, that layer's description is kept.
6. Open **Documentation and attachments**. Fill in the geologist, date, equipment, operator, weather, the geological
   documentation and notes, and attach photographs and documents. Then click **Save documentation**.
7. Several GEF files at once go into the site from **Files and backups → GEF (cones and borings)…**.
8. A SEP3 borehole database (the format of the German geological surveys, a Microsoft Access file `.mdb` or
   `.accdb`) goes into the site from **Files and backups → SEP3 database (.mdb, .accdb)…**: every boring with its
   position, elevation, final depth and dates, its layers (the petrography code as the material, with its textures, and
   the stratigraphy as the unit; the other codes and the sub-layers kept with each layer) and its groundwater
   readings. What could not be read (an unknown coordinate system, Gauss-Krüger coordinates) is listed.

## Options

| Field | What it changes |
|---|---|
| Classification | Normalised (Robertson 1990/2009, by Ic), not normalised (Robertson 1986 in the nine zones of 2010), or none (the profile from the changes of qt) |
| Water depth | The depth of the water below the ground for u₀; negative when the water stands above the ground (artesian) |
| Nkt | The cone factor of su = (qt − σv0)/Nkt (14 by default) |
| Net area ratio a | The cone's a of qt = qc + u₂(1 − a) |
| DPT category | DPL, DPM, DPH, DPSH-A or DPSH-B: the hammer, the fall, the cone and the default rods and anvil |
| Thinnest layer | Layers thinner than this join their neighbour in the profile |

## How it works

* **CPTu**: qt, Rf, Qt1, Fr, Bq, and Ic with the stress exponent n by iteration (Robertson & Wride 1998; Robertson
  2009). The normalised zones are 1–9, with the boundaries of zones 1, 8 and 9 marked A CONFERIR. Also given:
  * γ estimated from Rf and qt (Robertson & Cabal 2010) when no unit weight is known;
  * su = qn/Nkt, OCR = 0.33 Qt1;
  * Dr = √(Qtn/350) and φ' = 17.6 + 11 log Qtn (Kulhawy & Mayne 1990);
  * the equivalent N60 (Robertson 2012).

  The **dissipation** gives t50 and ch = 0.245 r²√Ir/t50 (Teh & Houlsby 1991).
* **DMT** (Marchetti 1980; TC16 2001): p0 and p1 from A and B corrected by ZM, ΔA and ΔB; ID, KD, ED and the
  material by ID. K0, OCR and cu for ID < 1.2; φ' for ID > 1.8; M = RM·ED.
* **PMT**: the pseudo-elastic range where the volume rises least per kPa, and EM = 2.66 (Vs + Vm) Δp/ΔV. The limit
  pressure is where the cavity doubles, by the straight line of 1/V; the creep pressure is at the end of the range.
  Raw readings are corrected for the membrane and the compliance.
* **DPT**: rd = M·g·h/(A·e) and the Dutch formula qd = rd·M/(M + M'), with M' the anvil and the rods down to the
  interval.
* **Vane**: su = T/(πD²(H/2 + D/6)), the remoulded su and the sensitivity. Bjerrum's μ is applied when the plasticity
  index is given.
* **Profiles**: a cone by its zones, a dilatometer by its material, and an SPT, DPT or PMT by binary segmentation of
  the logarithm of its values.

## From a script

```python
s = prj.terra_site("ILLUSTRATIVE Terra site")
res = s.field_results("CPT-08", water_m=-0.3)            # rows of qt, Rf, Ic, zone, su, Dr, φ', N60…
s.soil_profile("CPT-08", water_m=-0.3, apply=True)        # the layers from the cone
s.set_dmt("DMT-X", depth=[1.0, 1.2], A=[150, 170], B=[420, 460])
s.import_gef("CPT-11.gef"); s.export_gef("CPT-01", "CPT-01.gef")
s.import_table("DPT-02", "dpt.xlsx", "dpt", category="DPSH-B")
s.field_sheets("CPT-08", "CPT-08.pdf", scale=100)
rf.insitu.dissipation(times_s, u_kpa, u0=40.0)
```

## Limits and common problems

* The zones 1, 8 and 9 and the PMT and DPT values of the paid norms (ISO 22476-2 and -4, NF P94-110) are marked
  A CONFERIR.
* A point without a water level computes u₀ = 0. Type the water depth, or read the water level.
* GEF systems that are not EPSG codes (the Dutch RD, 31000) leave the point without coordinates. Place it on the map,
  or give its EPSG.
* UNI and GeProDo files are not read, because their specifications are not public.
* SEP3: ETRS89 / UTM coordinates are placed; Gauss-Krüger (DHDN) coordinates need a datum shift and are left out —
  convert them to ETRS89 / UTM first. Field names that differ from the SEP3 documentation are given in the mapping of
  `import_sep3` (script). The reading was checked on tables in the SEP3 layout, not yet on a database from a survey.

## Coverage

COVERAGE G6 (field tests with additional data), G7 (attachments and geological documentation), G9 (GEF, the .cpt
tables, SEP3 databases from 1.12.1; UNI and GeProDo not read), G11 (soil profiles from a boring, a CPT, an SPT,
DPT, PMT or DMT) — RockFace Terra 1.9.0 and 1.12.1.
