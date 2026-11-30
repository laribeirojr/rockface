# RockFace Terra: files, coordinates and backups

## What it is for

Bring holes into a site and send them out: **CSV** from a spreadsheet or another program, **AGS4 / AGS4_BR** (the
Brazilian geotechnical data format of ABGE 301/2024), the open **geo-exchange** format (`.geo.json`) and the points as
**KML** for Google Earth or a GIS; convert **coordinates** between SIRGAS 2000 UTM and latitude–longitude, one point or
a pasted list; and keep dated **backups** of the project.

## Before you start

A site in RockFace Terra (see *RockFace Terra: sites, holes, layers and water levels*). The tab **Files and backups**
works on the site chosen in the toolbar; **Coordinates** needs no site.

## Step by step

1. **Import into the site**:
   * **CSV…** — one row per hole (code, E, N with the zone or the EPSG code — or latitude and longitude —, ground
     elevation, depth, kind, and optionally a water level with its date), or one row per layer (hole, top, base,
     description, origin, texture, colour, state, unit). Column names in Portuguese, English or Spanish, with or
     without accents; comma, semicolon or tab; decimal point or comma; UTF-8 or Windows-1252. A hole that exists is
     updated.
   * **AGS4 / AGS4_BR…** — the groups PROJ, LOCA, HORN, GEOL, ISPT, WSTG, MONG/MOND and SAMP.
   * **geo-exchange (.geo.json)…** — holes and wells with their layers, construction and levels, and the water-level
     readings by campaign; a file imported again updates instead of duplicating.
   The report under the buttons says what was created, updated and read, and every warning (a line skipped and why,
   a rule of the file not met, personal data in a geo-exchange file).
2. **Export the site**: **AGS4_BR (ABGE 301)…**, **geo-exchange…**, **Points as KML…**, **Points as CSV…**. Keep
   *AGS: text without accents* ticked for a file that meets the rule of the format (ASCII only).
3. **Coordinates**: type E, N and the zone and click *UTM → latitude, longitude*, or type the latitude and longitude
   (decimal or degrees:minutes:seconds, like 23°33'00"S) and click *Latitude, longitude → UTM* — the zone comes from
   the longitude. For many points paste one per line — "E N zone" or "latitude longitude" — and click *Convert the
   list*; copy the result back to the spreadsheet.
4. **Backups**: *Back up now* copies the whole project, dated, to the folder `backups` beside it; the ten newest copies
   are kept. A backup opens like any project.

## Options

| Field | What it changes |
|---|---|
| AGS: text without accents | On: ASCII only (rule 1 of AGS4); off: UTF-8, for programs that accept it |
| Zone | 18S–25S and 18N–22N (SIRGAS 2000 / UTM; EPSG 31972–31985) |

## How it works

* **CSV**: the columns are recognised by name (code, E/N, zone and hemisphere, EPSG, latitude/longitude, elevation,
  depth, kind, water level and date; or hole, top, base and the layer fields). Points in another zone are converted
  to the site's zone; a row without a code or with E/N outside UTM is skipped with its line number.
* **AGS4_BR**: written by the rules of the format — every value in double quotes, lines ending in CR LF, the GROUP,
  HEADING, UNIT and TYPE lines, PROJ and TRAN with one line each, every unit, type and abbreviation declared in UNIT,
  TYPE and ABBR, the headings RockFace adds (the layer's colour and state, the campaign of a reading) declared in DICT;
  the SPT with the three 15 cm segments of the Brazilian practice (ISPT_GTR1–3 blows, ISPT_PTR1–3 penetrations,
  ISPT_SWP under the hammer's weight). Read files are checked by the same rules.
* **geo-exchange** (schema 1.1): the holes as GeoJSON points (longitude, latitude) with the typed coordinates and
  their EPSG code, layers, construction, levels while drilling, and the readings by campaign with their status. The
  checks the format's JSON Schema cannot do are made on reading: depths in order, points inside Brazil, typed
  coordinates within 1 m of the point, no personal data. The format's schema lists only the three programs of its
  ecosystem as writers: the files RockFace writes, with `"app": "rockface"`, are read back by RockFace but refused by
  the format's own validator until it admits another writer.
* **KML**: a folder per kind of hole, each point with its code, kind, depth, elevation and coordinates.
* **Coordinates**: SIRGAS 2000 (GRS80) transverse Mercator by Krüger's series (Karney 2011); checked against PROJ.
* **Backups**: SQLite's online backup, consistent while the project is open; a server database is copied whole to a
  project file.

## From a script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.import_csv("points.csv"); s.last_report.warnings
s.write_ags("site.ags")                      # AGS4_BR, ASCII
t = prj.read_ags("other.ags")                 # a new site named after its PROJ group
s.read_geo_json("network.geo.json"); s.write_geo_json("site.geo.json")
s.export_kml("site.kml"); s.export_points_csv("points.csv")
rf.utm_to_geo(333624.18, 7394647.52, 23)      # (-23.55, -46.63)
rf.geo_to_utm(-23.55, -46.63)                 # (333624.18…, 7394647.52…, "23S", 31983)
rf.terra.make_backup(prj.raw, keep=10)
```

## Limits and common problems

* The files of the field tests (GEF, .cpt, .dat and CSV tables) are read on the **Field tests** tab (*RockFace Terra:
  cone, dynamic probing, dilatometer, pressuremeter and vane tests*); UNI and GeProDo are not read, because their
  specifications are not public.
* Datums other than SIRGAS 2000, WGS 84 and (from 1.12.1) ETRS89 (SAD 69, Córrego Alegre, DHDN) are refused:
  convert them first.
* AGS4 text without accents loses the accents in descriptions; untick the option when the receiving program reads
  UTF-8.

## Coverage

COVERAGE E30 (CSV and backup), E31 (geo-exchange), EF9 (UTM SIRGAS 2000 converter), G8 (import of AGS) — RockFace Terra
1.5.0.
