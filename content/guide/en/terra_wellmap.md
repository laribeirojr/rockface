# RockFace Terra: well map and GIS

## What it is for

A site's holes are usually shown on a plan: where each collar is, where a deviated hole goes, and what lies around
them — roads, lots, streams, an old survey drawing. The **well map** draws the holes in plan over the base maps,
in the site's coordinate system, and writes the map and the holes to the formats that GIS and CAD programs read:
the hole locations as shapefiles, MapInfo and KML files, the map as a georeferenced PDF or a picture with its world
file, and a hole's curves as a LAS file.

## Before you start

* The holes need their coordinates (easting and northing), from the holes or from a collar table (see *Data
  tables*). Deviated holes need their surveys.
* Open the map with **Tables → Well map…**.
* Coordinate systems need the `pyproj` package, which comes with the `formats` extra (`pip install
  "rockface[formats]"`).

## Step by step

1. **Coordinate system…** (at the top). The site's system is SIRGAS 2000 / UTM by default, from the site's EPSG
   code. Type an EPSG code or part of a name, such as `31983` or `UTM zone 23S`, and pick it from the list. A WKT or
   PROJ text is accepted too.
2. **Map** tab:
   * the page, its size and orientation, the margins and the title (`{site}` puts the site's name);
   * the **limits**: from the holes, with a border in per cent, or typed (X and Y minimum and maximum);
   * **deviated paths**: each hole's path in plan, from its survey, ending in a small circle at the bottom of the
     hole; without them, only the collars;
   * the **symbol**, its size and colour; or a **scheme** (see *Log designer*) and the value it reads, such as the
     hole's kind or a column of a collar table, to give each hole its own symbol, colour and size;
   * two **labels** beside each collar: the hole ID, the elevation, the final depth, the kind or any column of a
     collar table;
   * the **grid** with its coordinates, the **north arrow** and the **scale bar**;
   * the **base maps** and the **maps and orthophotos** shown or hidden.
3. **Holes shown** tab: untick a hole to hide it on the map.
4. **Base maps** tab:
   * **Add a vector file…**: shapefiles (`.shp` with its `.dbf` and `.prj`), DXF, KML and KMZ, GPX, MapInfo MIF/MID
     and uncompressed E00. Points, lines and polygons are read with their attributes.
   * The file's own system (its `.prj`, or longitude and latitude for KML, GPX and MIF in WGS 84) is used to
     reproject it to the site's system. A file without a system is taken as the site's when it lies near the holes;
     otherwise RockFace asks which system it is in.
   * Each layer has its line colour, width, fill for polygons, a label of points from one of its attributes, and is
     shown or hidden by its tick.
   * **Add a PDF page…**: a page with a georeference (a geospatial PDF) is cut to its map area and added to the
     site's maps and orthophotos, in place; a plain page is placed by the coordinates of its corners, which you
     type. Pictures with a world file are added under **Maps and orthophotos** (see *The
     terrain and the 3-D geological model*).
5. **Export**:
   * **PDF**: vector, and georeferenced (a geospatial PDF that GIS programs place on the map); **PDF (picture)**:
     the page as a picture, georeferenced too;
   * **DXF**, **DWG**, **SVG**, **EPS**, **EMF**: the sheet as drawings;
   * **PNG**, **JPEG**, **TIFF**, **BMP**, **GIF**: the map area alone at the resolution you choose, with its world
     file (`.pgw`, `.jgw`, `.tfw`…) and its `.prj`, so that a GIS program places it;
   * **SHP**: the collars with their attributes, and the paths in a second file (`_paths.shp`), in the site's
     system; **MIF**, **KML**, **KMZ**: the same in WGS 84.
6. A map can also go into a log: in the *Log designer*, the **Drawing** tab, **Add → Well map** draws the map in a
   box of the header or footer, with the log's hole ringed in red.
7. **Tables → Export → Hole as LAS 2.0…** writes a hole's numeric columns of a depth table as a LAS file, for
   log-analysis programs.
8. **Pick holes**, then click the holes of a section in order on the map (a second click drops one); **Make a
   log section…** opens them in *Log sections, 3-D and project files*.

## How it works

* The map has the same scale on both axes. The scale bar and the ratio 1:N are those of the printed page.
* A path in plan is the hole's horizontal displacement from its survey (minimum curvature by default): a hole of
  60 m inclined 30° from the vertical reaches 30 m from its collar.
* A reprojection goes from the file's system to the site's with PROJ. A **datum-shift grid** (an NTv2 `.gsb`
  file) can be given in a script for old datums; its shifts are applied on the way to WGS 84.
* A world file holds six numbers: the pixel's width, two rotations (zero), the pixel's height (negative) and the
  centre of the top-left pixel.
* The geospatial PDF keeps the map area's corners in latitude and longitude, with the site's system, so that a
  GIS program places the page.

## From a script

```python
s = prj.terra_example()
print(s.crs())                                   # EPSG:31983
s.add_basemap("roads.shp")                       # reprojected from its .prj
s.add_basemap("lots.dxf", crs="EPSG:31983", fill="#e8efe0")
s.write_map("map.pdf", label2="elevation")       # geospatial PDF
s.write_map("map.png", dpi=300)                  # with map.pgw and map.prj
s.write_holes("holes.shp")
s.write_las("Logs", "SP-01", "SP-01.las")
print(rf.transform_points([(-46.5, -23.5)], "EPSG:4326", s.crs()))
```

## Limits and common problems

* Compressed E00 files are not read: export the coverage uncompressed.
* MIF texts, arcs, rectangles and ellipses are skipped; points, lines, polylines and regions are read.
* A file without a system that lies far from the holes cannot be placed until you say its system.
* A geospatial PDF is placed by the corners of its map area; a strongly rotated map is placed by its bounding box.
* Base maps are kept in the project. A large shapefile makes the project larger.

## Coverage

COVERAGE ST21, ST22, ST23, ST24 — RockFace Terra 1.19.0; ST25 — 1.20.0.
