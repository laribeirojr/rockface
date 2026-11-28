# RockFace Terra: el catálogo de suelos, tramas y colores

## Para qué sirve

Guardar los suelos de una obra en un catálogo. Cada suelo tiene:

* un código y un nombre;
* sus texturas, que eligen la trama;
* un color de relleno;
* sus pesos unitarios y sus parámetros de resistencia.

El catálogo **crece solo** a medida que se registran las capas de los sondeos. **Toma sus parámetros de los
ensayos** que están dentro de las capas del suelo. **Dibuja** cada perfil, hoja de ensayo y sección con la trama y el
color del suelo.

## Antes de empezar

Una obra con capas. La obra de ejemplo tiene sus seis suelos con sus pesos unitarios.

## Paso a paso

1. Abra la pestaña **Suelos**. Cada suelo hallado en las capas aparece, con su origen: *layers* (capas), *tests*
   (ensayos) o *user* (usuario).
2. Edite una celda: el nombre, las texturas, el color en #rrggbb, γ, γsat, φ', c', su, E o notas. Luego pulse
   **Guardar**. **Agregar** y **Quitar** cambian la lista.
3. Seleccione un suelo y pulse **Parámetros de los ensayos**. El cuadro muestra las medianas de lo que dan los ensayos
   dentro de sus capas, con cuántas lecturas cada una:
   * γ, su, Dr, φ' y N60 de los conos;
   * ID, KD, ED y M de los dilatómetros;
   * EM y pL de los presiómetros;
   * su de la veleta;
   * N del SPT.
4. **Adoptar** escribe γ, φ' y su en el suelo (su de la veleta cuando la hay). El origen del suelo pasa a ser
   *tests*.
5. **De las capas** verifica en el catálogo una obra hecha antes de la 1.9.0.
6. **Tramas y colores** escribe el catálogo de tramas (PDF o DXF): la trama de cada textura y la muestra de cada suelo,
   con sus parámetros.

## Opciones

| Campo | Qué cambia |
|---|---|
| Código | La identidad del suelo. Una capa pertenece a un suelo por su propio código (``site.assign_soil``) o por su material: "Argila orgânica" → ARGILA-ORGANICA |
| Textura, subordinada | La trama: la predominante completa, la subordinada espaciada |
| Color | El relleno del suelo en los perfiles y hojas. Vacío, el color de la textura |
| γ | El peso unitario usado en las tensiones de los ensayos de campo |

## Cómo funciona

* **Durante el registro** (GL5): guardar las capas de un sondeo agrega el suelo de cada capa que el catálogo todavía no
  tiene.
* **Por los ensayos** (G10): cada ensayo de cada sondeo cuya capa es ese suelo, dentro de la capa. Medianas, para que
  unas pocas lecturas extrañas no las muevan.
* **Tramas** (GL2): RockFace dibuja sus propias tramas, una por textura (puntos para arena, trazos para arcilla, trazos
  y puntos para limo, círculos para grava…). No se copia ningún catálogo de otro programa ni ningún dibujo de norma.
  Los colores son del usuario.

## Desde un script

```python
s.soils()                                         # el catálogo
s.set_soil(code="ARGILA-ORGANICA", name="Argila orgânica", texture="clay", texture2="organic",
           colour="#8a9a7a", gamma=14.5)
p = s.soil_parameters("ARGILA-ORGANICA")          # {"su": {"value", "count"}, …}
s.adopt_soil_parameters("ARGILA-ORGANICA", keys=("gamma", "su"))
s.assign_soil("SP-03", 1.2, "ARGILA-ORGANICA")    # la capa que empieza a 1,2 m
s.pattern_sheet("tramas.pdf")
```

## Límites y problemas comunes

* Dos suelos con el mismo material son un solo suelo. Dé a la capa su propio código para separarla.
* Los parámetros son estadísticas de los ensayos. El ingeniero los adopta o no: nada cambia un suelo por sí solo.

## Cobertura

COVERAGE G10 (suelos adoptados de los ensayos), GL2 (tramas y colores propios de RockFace), GL5 (el catálogo hecho
durante el registro de los sondeos) — RockFace Terra 1.9.0.
