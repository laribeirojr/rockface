# RockFace Terra: data tables

## What it is for

Logs, maps and sections are drawn from data, and the data often arrive as Excel spreadsheets, text files, LAS files from a
logging contractor or a laboratory's database. The **Tables** tab keeps that data in the site as tables of any
number of holes (boreholes, wells, test points), told apart by their **hole ID**:

* **Collars**: hole ID, easting, northing, elevation, starting and ending depth, and the inclination and azimuth of a
  straight inclined hole.
* **Depth**: values at depths (moisture, a gamma-ray log, a cone's resistance).
* **Interval**: values from–to (an assay, a geotechnical unit).
* **Lithology**: a keyword from–to, its description and the **indent** of a grain-size profile (a percentage, a
  keyword or a value on a scale).
* **Survey**: depth, inclination (or dip) and azimuth of a deviated hole.
* **Text items**: notes at depths. **Well construction**: items from–to with their outer and inner diameters.
  **Range**: pixel rows of a scanned log against depths. **Project settings**: name, company, location, leader,
  drilling date, comments.

Each kind has its **required columns** (marked \*), which cannot be renamed or deleted, and takes any number of
your own columns, each with a name, a description and a unit.

## Before you start

* Choose the site at the top of the Terra window.
* Excel, OpenDocument and Access files need nothing else. A database server needs its driver (for ODBC,
  `pyodbc`).

## Step by step

1. **Open…** a file: text (CSV, TXT, DAT, PRN), a workbook (XLSX, XLS, ODS), a LAS file (1.2, 2.0 or 3.0) or a
   database (Access, SQLite). Choose the **kind of table**. Then set the options:
   * text: the delimiter, the text qualifier, the row of the titles, the rows to skip, the decimal symbol, fixed
     widths, the encoding;
   * a workbook: its sheet;
   * a database: its table, or a query in SQL;
   * a LAS file: depths in feet converted to metres. Its well name becomes the hole ID.
2. Check the **mapping**: each column of the table and the column of the source it comes from. Matching names
   (in English, Portuguese or Spanish) are mapped for you. **Create the source's other columns** keeps the rest.
   The preview shows the first rows.
3. **Open several…** opens many files at once, for example a LAS file per hole into one depth table. With a table
   selected, **Open…** can also add a file's rows to it.
4. Edit in the grid. Type in a cell. Typing in the last row adds a row. **Ctrl+V** pastes cells copied from a
   spreadsheet. Double-click a column title for its name, description and unit. The **Rows** and **Columns** menus
   insert, delete and clear.
5. **Data** menu:
   * **Sort** by up to three columns;
   * **Transform**: a formula of the columns, for example `to - {from}`, `if(N >= 10, 1, 0)`, `log10(C5)`;
   * **Statistics** of the selected columns: mean, median, quartiles, standard deviation of the sample or the
     population, the confidence interval of the mean, skewness, kurtosis and a normality test. A null value can be
     excluded;
   * **Transpose**;
   * **Reload from the source**.

   **Find and replace** takes `*` and `?`.
6. **Convert** a depth table into an interval table (each value down to the next depth), an interval table into a
   lithology table, text into numbers and numbers into text (with leading zeros).
7. **Holes**:
   * **Write to the holes** turns a collar table into the site's holes (new ones created, the others moved), a
     lithology table into their layers, and a survey table into their surveys;
   * **From the holes** makes these tables from the site;
   * hole IDs can be renamed, given to empty rows or removed;
   * **Inclination ⇄ dip** sets how a survey's angles are read.
8. **TVD**:
   * **Create TVD, X, Y, Z** adds the true vertical depth and the position of every row;
   * **Export XYZ** writes the hole ID, X, Y and Z of every row, for gridding or 3-D programs.

   Both use one of five methods: minimum curvature, radius of curvature, balanced tangential, average angle or
   tangential.
9. **Export** the table (CSV, TXT, DAT with its delimiter and decimal symbol, XLSX, SYLK, BLN, BNA), or **every
   table to one workbook**, one per sheet.

## How it works

* A hole with a survey is drawn along it. Wherever Terra needs the elevation of a depth (logs, sections, the 3-D
  model), it comes from the hole's path. A hole without a survey goes straight at its inclination, as before.
* **Minimum curvature** joins the stations by arcs of a circle. **Radius of curvature** lets the inclination and the
  azimuth change evenly. **Balanced tangential** and **average angle** average the directions of the two stations.
  **Tangential** takes the lower station's direction, and is the crudest.
* A depth between two stations lies on the same arc or line as the stations, so a sample between them is placed
  consistently.
* The statistics test normality by Kolmogorov–Smirnov, with Lilliefors' critical value. That value is the right one
  when the mean and the deviation come from the data.

## From a script

```python
s = prj.terra_example()
t = s.open_table("logs/SP-01.las", "depth")                 # LAS 1.2, 2.0 or 3.0
s.import_into_table(t.name, "logs/SP-02.las")
s.new_table("survey", "Survey", rows=[["SP-03", 0, 0, 0], ["SP-03", 20, 12, 135]])
s.apply_table("Survey")                                     # SP-03 now follows its survey
s.positions("SP-03", [10, 20], method="minimum_curvature")
s.transform_table(t.name, "GR_API", "GR * 1.0")
s.table_statistics(t.name, "GR", exclude=-999.25)
s.write_xyz(t.name, "logs_xyz.csv")
rf.terra_tables.read_las("a.las")["rows"]
```

## Limits and common problems

* A table belongs to one site. To use it in another, export it and open it there.
* Writing a lithology table to the holes replaces their layers. Make a table **From the holes** first to keep a
  copy.
* Dates are kept as text.
* A LAS file's depth is converted from feet when its unit says so (F, FT). Other curves keep their units.
* Very large tables (hundreds of thousands of rows) are better kept in a database and read with a query.

## Coverage

COVERAGE ST1, ST2, ST3, ST4, ST5 — RockFace Terra 1.16.0.
