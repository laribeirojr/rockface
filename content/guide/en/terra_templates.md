# RockFace Terra: templates and output at scale (PDF, DXF, Word, DWG)

## What it is for

Set once what a company uses on every site, and print at an exact scale.

**Templates**:

* the input data of new holes and tests;
* the output (the log's layout, scale and file format);
* the column mappings of the tables it imports;
* the columns it exports.

They are gathered in **template sets**. An **administrator** alone may change a locked set.

**Output at scale**: the boring logs and field-test sheets at 1:50, 1:100 or 1:200 exactly. Besides PDF and DXF they
go to **Word** and to **DWG**.

## Before you start

Nothing for the templates. DWG needs the free ODA File Converter of the Open Design Alliance, installed by you.

## Step by step

1. In **SPT and log**, choose **Metres per sheet**: 20 m, 18 m, or an exact scale 1:50, 1:100
   or 1:200.
2. **Log as PDF…**, **Log as DXF…**, **Log as Word…** and **Log as DWG…** write the log. A field test's sheet has the
   same choices.
3. **Templates…** opens the template sets:
   * **RockFace** is the built-in set, read-only. It holds the ABGE layouts, the scales, the cone, DPT, DMT,
     pressuremeter and vane defaults, and two import mappings.
   * **New set (copy)…** copies the set shown under a new name.
   * Choose the **Kind**. Select a template to see it as text, edit the text and click **Save template…**.
   * **Administrator and lock…** names the administrator and locks or unlocks the set.
   * **Export set…** and **Import set…** carry a set to other projects and colleagues as a JSON file.
   * **Use** with an output template selected puts its options into the log's form.

## Options

| Template kind | Its values |
|---|---|
| Input data | `hole`: fields of a new hole (method, diameter_mm, casing_m…); `cpt`, `dpt`, `dmt`, `pmt`, `vt`: the test's parameters |
| Output | `scale` or `metres_per_sheet`, `curves` (abge or nspt), `n_max`, `lang`, `criterion`, `title`, `notes`, `format` (pdf, dxf, docx, dwg) |
| Import mapping | `kind` (cpt, dpt, dmt, pmt, vt, layers), `mapping` {field: column}, `units` {field: unit} |
| Export | `columns` of the points table |

## How it works

* **Scale**: the depth axis of a sheet is 182 mm long, so 1:scale holds 0.182 × scale metres (18.2 m at 1:100). One
  metre is exactly 1000/scale mm on the paper.
* **Word**: one page per sheet, at the sheet's own size, each sheet a 200 dpi picture.
* **DWG**: the format is closed, and the free libraries that write it are GPL. RockFace therefore writes the DXF, and
  the ODA File Converter, run as a separate program, turns it into DWG. RockFace looks for the converter in the
  variable `ROCKFACE_ODA`, on the PATH, and in its usual folders.
* **PDF pages** have each sheet's size: A4 portrait logs, and the A4 or A3 landscape map of 1.8.0.
* **Locked sets**: only the administrator, by the project user name, changes or unlocks the set. RockFace's own set
  is never changed.

## From a script

```python
s.write_log("SP-14", "SP-14.docx", scale=100)
s.write_log("SP-14", "SP-14.dwg", scale=100)                # with the ODA File Converter
prj.new_terra_template_set("ILLUSTRATIVE firm", admin="ana", copy_of="RockFace")
prj.put_terra_template("ILLUSTRATIVE firm", "output", "Ours", {"scale": 100, "format": "docx"})
prj.lock_terra_templates("ILLUSTRATIVE firm", "ana", user="ana")
prj.export_terra_templates("ILLUSTRATIVE firm", "templates.json")
```

## Limits and common problems

* "DWG needs the ODA File Converter…": install it, or set `ROCKFACE_ODA` to its path. DXF works without it.
* A locked set refuses changes from anyone but its administrator: ask them, or make a copy.

## Coverage

COVERAGE GL1 (templates of input, output, import and export, sets with an administrator), GL4 (scaled output: PDF,
DXF, Word; DWG through the user's ODA File Converter) — RockFace Terra 1.9.0.
