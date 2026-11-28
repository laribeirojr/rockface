# RockFace Terra: the soil catalogue, patterns and colours

## What it is for

Keep the soils of a site in one catalogue. Each soil has:

* a code and a name;
* its textures, which choose the pattern;
* a fill colour;
* its unit weights and strength parameters.

The catalogue **grows by itself** as the borings' layers are entered. It **takes its parameters from the tests**
inside the soil's layers. It **draws** every log, field-test sheet and section with the soil's pattern and colour.

## Before you start

A site with layers. The example site has its six soils with their unit weights.

## Step by step

1. Open the **Soils** tab. Every soil met in the layers is listed, with its source: *layers*, *tests* or *user*.
2. Edit a cell: the name, the textures, the colour as #rrggbb, γ, γsat, φ', c', su, E or notes. Then click **Save**.
   **Add** and **Remove** change the list.
3. Select a soil and click **Parameters from the tests**. The box shows the medians of what the tests give inside its
   layers, with how many readings each:
   * γ, su, Dr, φ' and N60 of the cones;
   * ID, KD, ED and M of the dilatometers;
   * EM and pL of the pressuremeters;
   * su of the vane;
   * N of the SPT.
4. **Adopt** writes γ, φ' and su into the soil (su from the vane when there is one). The soil's source becomes
   *tests*.
5. **From the layers** checks a site made before 1.9.0 into the catalogue.
6. **Patterns and colours** writes the pattern catalogue (PDF or DXF): every texture's pattern and every soil's
   swatch with its parameters.

## Options

| Field | What it changes |
|---|---|
| Code | The soil's identity. A layer belongs to a soil by its own code (``site.assign_soil``) or by its material: "Argila orgânica" → ARGILA-ORGANICA |
| Texture, subordinate | The pattern: the predominant one full, the subordinate one sparse |
| Colour | The fill of the soil in the logs and sheets. When empty, the texture's own colour |
| γ | The unit weight used for the stresses of the field tests |

## How it works

* **While entering** (GL5): saving a hole's layers adds the soil of every layer that the catalogue does not have yet.
* **From the tests** (G10): every test of every hole whose layer is that soil, inside the layer. Medians, so a few
  odd readings do not move them.
* **Patterns** (GL2): RockFace draws its own patterns, one per texture (dots for sand, dashes for clay, dashes and
  dots for silt, circles for gravel…). No catalogue of another program and no drawing of a norm is copied. The
  colours are the user's.

## From a script

```python
s.soils()                                         # the catalogue
s.set_soil(code="ARGILA-ORGANICA", name="Argila orgânica", texture="clay", texture2="organic",
           colour="#8a9a7a", gamma=14.5)
p = s.soil_parameters("ARGILA-ORGANICA")          # {"su": {"value", "count"}, …}
s.adopt_soil_parameters("ARGILA-ORGANICA", keys=("gamma", "su"))
s.assign_soil("SP-03", 1.2, "ARGILA-ORGANICA")    # the layer from 1.2 m
s.pattern_sheet("patterns.pdf")
```

## Limits and common problems

* Two soils with the same material are one soil. Give a layer its own code to keep it apart.
* The parameters are statistics of the tests. The engineer adopts them or not: nothing changes a soil by itself.

## Coverage

COVERAGE G10 (soils adopted from the tests), GL2 (patterns and colours, RockFace's own), GL5 (the catalogue made
while the borings are entered) — RockFace Terra 1.9.0.
