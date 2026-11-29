# RockFace Terra: log designer

## What it is for

The boring log of a hole has a fixed layout. Sometimes a log must show something else: geophysical curves beside
the lithology, an assay as bars, a grain-size profile, samples as symbols, zones of a classification. The **log
designer** composes a log freely from the site's tables. You choose the columns side by side under a header and over
a footer, and the design draws for any hole, page by page.

## Before you start

* The data are in **Terra → Tables** (see *Data tables*). The lithology and the descriptions can also come straight
  from the holes' layers.
* Open the designer with **Tables → Log designer…**. The first time, it offers a standard design to start from:
  * the header: the site, the hole and its coordinates;
  * the depth;
  * the lithology, with the soils' colours and patterns and a grain-size indent;
  * the descriptions;
  * the curves of the first depth table;
  * a legend and a scale bar.

## Step by step

1. **Page and depths** tab:
   * the page: A4, A3, Letter, Legal or any size, portrait or landscape, with its margins;
   * the **depth range**: from the data, from the collar, or typed;
   * the **scale** 1:N;
   * down the page, measured depth or **true vertical depth**. A deviated hole follows its survey.
   * the header on every page or on the first only, and the footer on every page or on the last only;
   * **one continuous sheet** instead of pages.
2. **Columns** tab: **Add a column** of one of ten types. **Up** and **Down** change the order, and each column has
   its width (or a fixed x) and title.
   * **Depth**: measured depth, elevation or TVD, major and minor ticks.
   * **Curves**: several per column, with lines and symbols, a linear or logarithmic scale and wrap-around. They can
     be filled to the left, to the right, to a value, or between two curves, with a second colour where the curves
     cross.
   * **Lithology**: colours and patterns from a scheme. The **indent** draws a grain-size profile, by percentage,
     by keyword (an indent scheme) or by a value on a scale. Contacts and labels are optional.
   * **Text**: the descriptions of intervals, wrapped. Several columns can be joined by a separator, with their
     titles if you like.
   * **Notes at depths**: text items with a leader line.
   * **Zone bar**: labelled bands, coloured by a keyword or range scheme.
   * **Bars**: drawn from a base value. With **polarity**, positive values go to one side of zero and negative
     values to the other, in two colours.
   * **Percentages**: several columns stacked to 100 %.
   * **Posts** and **classed posts**: symbols at depths with labels, and classes by value ranges.
3. **Schemes…** link values to fills, patterns, lines, symbols and labels. Four kinds:
   * **keyword**: matched on the whole value or as part of it, with or without case;
   * **range**: from–up to;
   * **lithology**;
   * **indent**.

   Make one **from a column** of a table, which uses its distinct values or equal classes. Or make one **from the
   soils**, the site's catalogue with its colours and patterns.
4. **Drawing** tab: add the drawing objects:
   * text;
   * lines, polylines, polygons, rectangles (with rounded corners), ellipses;
   * unconformities (a wavy line);
   * images;
   * the **legend** of a scheme;
   * a **scale bar**.

   Put each object in the header, the footer or the log, where it can be anchored at a depth. Points are in
   millimetres. **Text** can be linked to the data with `{hole_id}`, `{easting}`, `{northing}`, `{elevation}`,
   `{site}`, `{company}`, `{page}`, `{pages}` and `{scale}`, or with a column of a collar or settings table, such as
   `{settings:Driller}`. **Arrange** the selected objects: align them, give them the same size, space them evenly,
   or bring them forward or send them back.
5. Choose the **hole** at the top. Turn the pages with ◀ ▶. **Export** to PDF, DXF, Word, DWG or PNG.

## How it works

* A depth goes down the page at the scale: 1:100 puts 10 mm for each metre. With true vertical depth, each depth
  first goes through the hole's path.
* A curve's value goes across its column between the minimum and maximum (from the data when left empty). A
  logarithmic scale is used for resistivities. With wrap-around, a value past the maximum comes back from the left
  instead of being cut.
* A lithology indent of 55 % draws the interval over 55 % of the column's width. The standard grain-size indents are:

  | Clay | Silt | Sand | Gravel | Boulders | Rock |
  |---|---|---|---|---|---|
  | 20 % | 35 % | 55 % | 75 % | 95 % | 100 % |
* A page holds the depths the room under its header, title band and footer allows. The next page starts where the
  last one ended.

## From a script

```python
s = prj.terra_example()
d = s.new_design("Gamma log", starter=True)                 # header, depth, lithology, descriptions
d["columns"].append(rf.terra_designer.new_column("bar", table="Logs", column="SP", polarity=True))
s.save_design(d)
s.scheme_from_soils()
s.write_design("Gamma log", "SP-01", "SP-01.pdf")
```

## Limits and common problems

* A column without data for the chosen hole is drawn empty, with only its frame and title.
* The patterns are RockFace's own: sand, silt, clay, gravel, boulders, organic, peat, fill, rock and a diagonal
  hatch.
* The colours of lines and symbols go into the PDF and the images. The DXF keeps them by layer.
* The **graphic**, **scanned (raster)**, **tadpole**, **crossplot** and **function** columns, templates applied to
  many holes, several holes side by side, and every hole at once come in RockFace Terra 1.18.0.

## Coverage

COVERAGE ST6, ST7, ST8, ST9, ST10, ST11, ST12, ST13, ST14 — RockFace Terra 1.17.0.
