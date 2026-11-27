# RockFace Terra: la hoja de campo y las calculadoras del sondeo

## Para qué sirve

Imprimir la **hoja de campo del SPT** para el sondista y su **planilla**, leer la planilla llena de vuelta en el
sondeo y calcular en el momento lo que un sondeo necesita: el **número mínimo de sondeos** de la NBR 8036, la
**compacidad o consistencia** de un N_SPT, las **cotas** de capas y niveles de agua desde la boca y el **ensayo de
avance por lavado**.

## Antes de empezar

Nada para las calculadoras. Para una hoja con el nombre y la profundidad del sondeo, elija antes el sondeo.

## Paso a paso

1. **SPT y perfil → Hoja de campo en blanco…** escribe un PDF A4 con el encabezado (obra, cliente, sondeo,
   coordenadas, cota, fechas, sondista, método), una fila por metro con los tres segmentos (golpes y centímetros), la
   penetración con el peso propio, el revestimiento, el material y las observaciones, y la tabla del nivel de agua.
2. **Planilla de campo…** escribe las mismas filas en Excel (XLSX) o CSV con las columnas `depth_m`, `b1`, `p1`,
   `b2`, `p2`, `b3`, `p3`, `self_weight_cm`, `casing_m`, `material`, `remarks`.
3. Después del campo, **Leer una planilla llena…** carga cada fila con golpes como el SPT de su profundidad. Las filas
   sin golpes se omiten; una fila fuera de las reglas se omite con su número de línea y el motivo.
4. Abra la pestaña **Calculadoras** y complete el cuadro que necesite; **Calcular** escribe la respuesta debajo.

## Opciones

| Calculadora | Campos |
|---|---|
| Número mínimo de sondeos (NBR 8036) | La proyección construida en m²; o, aún sin planta, el largo y el ancho del lote |
| Compacidad y consistencia | N_SPT; arenas y limos arenosos, o arcillas y limos arcillosos |
| Cotas | La cota de la boca, las profundidades, la inclinación del sondeo desde la vertical |
| Ensayo de avance por lavado | El avance en cada 10 minutos, en cm |

## Cómo funciona

* **NBR 8036**: un sondeo por cada 200 m² de proyección construida hasta 1 200 m²; uno más por cada 400 m² que
  excedan, hasta 2 400 m²; al menos dos hasta 200 m² y tres hasta 400 m²; por encima de 2 400 m² aparece la cuenta de
  2 400 m² y se pide el plan particular de la norma. Sin planta, una malla con como máximo 100 m entre sondeos sobre
  el lote, al menos tres.
* **Estados**: las clases de la NBR 6484:2020, anexo A — suelta hasta 4, poco compacta 5–8, medianamente compacta
  9–18, compacta 19–40, muy compacta por encima de 40; muy blanda hasta 2, blanda 3–5, media 6–10, firme 11–19, muy
  firme 20–30, dura por encima de 30.
* **Cotas**: boca − profundidad × cos(inclinación).
* **Lavado**: impenetrable cuando el avance queda por debajo de 5 cm en cada uno de tres períodos seguidos de 10
  minutos; clases L1 (menos de 2 cm), L2 (2–10 cm) y L3 (más de 10 cm) por período (ABGE 103 y 109).

## Desde un script

```python
rf.min_borings(900)                    # {"n": 5, "rule": "…", "plan_needed": False}
rf.min_borings(length_m=250, width_m=120)
rf.spt_state(12, "clay")               # "Firme" con la interfaz en español
rf.terra.spt.elevations(24.5, [1.25, 7.4], inclination_deg=0)
rf.terra.spt.washing_impenetrable([6, 4, 3, 2])
s.field_sheet("hoja.pdf", "SP-21", 20); s.field_sheet("hoja.xlsx", "SP-21", 20)
s.read_field_sheet("SP-21", "llena.xlsx")   # {"spt": n, "skipped": [(fila, motivo)]}
```

## Límites y problemas comunes

* La regla de profundidad de la NBR 8036 no está en la calculadora: la profundidad de cada sondeo la da su criterio
  de parada (vea *RockFace Terra: el SPT y el perfil del sondeo*).
* La planilla debe conservar los nombres de las columnas; sirven la coma o el punto decimal.

## Cobertura

COVERAGE EF1 (número mínimo de sondeos, NBR 8036), EF3 (compacidad y consistencia, NBR 6484), EF5 y E32 (la hoja de
campo y su planilla), EF6 (cotas de capas y nivel de agua) — RockFace Terra 1.6.0.
