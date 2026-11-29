# RockFace Terra: la imagen de pozo

## Para qué sirve

Traer la **imagen desenrollada de la pared** y la **tabla de estructuras** de un televiewer óptico o acústico,
verificar cada fila, ver cada estructura como su **sinusoide** en la pared y en el **testigo virtual**, e imprimir las
**hojas 1:50** con la **red de Schmidt** de los polos y la **roseta** de las direcciones de buzamiento.

## Antes de empezar

Un sondeo cuya parte en roca fue registrada: la imagen (PNG, JPEG o TIFF, con el borde izquierdo al norte, como la
entrega la empresa de perfilaje) y la tabla de estructuras (CSV o texto separado por tabuladores).

## Paso a paso

1. Elija el sondeo, abra **Roca → Televiewer** y haga clic en **Imagen de la pared…**. La imagen se coloca sobre el
   tramo rotativo del sondeo.
2. Elija **Agregar a las estructuras del televiewer** o **Reemplazar las estructuras del televiewer** y haga clic en
   **Tabla de estructuras…**. El mensaje lista las filas leídas y cada fila rechazada con su línea y su motivo.
3. La vista previa muestra la primera hoja: la pared con las sinusoides en rojo, el testigo virtual y la lista de
   estructuras con buzamiento, dirección, clase y tipo.
4. **Hojas 1:50 en PDF…** o **en DXF…** escribe cada hoja de 8 m y una última hoja con la red y la roseta.
5. **Proponer sinusoides (IA)…** propone los planos en la imagen con su actitud real, para que usted los acepte
   (vea *IA en las cajas de testigos, las imágenes de pozo y los perfiles escaneados*).

## Opciones

| Campo | Qué cambia |
|---|---|
| Agregar / Reemplazar | Conservar las estructuras del televiewer ya leídas, o reemplazarlas; la descripción del testigo nunca se toca |

## Cómo funciona

* **La tabla**: las columnas se encuentran por su nombre en español, portugués o inglés (profundidad, buzamiento,
  azimut o dirección de buzamiento, tipo, abertura); coma, punto y coma o tabulador; punto o coma decimal. Una fila se
  rechaza cuando un número no se puede leer, falta la profundidad o el buzamiento, la profundidad está fuera del
  sondeo, el buzamiento fuera de 0–90° o la dirección fuera de 0–360°.
* **Convenciones** (la ABGE 105 las deja abiertas): el borde izquierdo de la imagen es el norte; buzamiento desde la
  horizontal, dirección desde el norte; en un sondeo vertical de radio r, un plano a la profundidad d con buzamiento δ
  hacia α corta la pared a lo largo de d + r·tan δ·cos(θ − α).
* **La red**: igual área (Schmidt), hemisferio inferior, polos de los planos, círculos cada 10°. **La roseta**: las
  direcciones de buzamiento en clases de 10°. El plano medio de las estructuras se escribe debajo.
* **El testigo virtual**: la imagen enrollada en un cilindro y vista desde el sur, sombreada hacia los bordes.

## Desde un script

```python
s.televiewer_image("SM-02", "pared.png", 15.13, 21.83, diameter_mm=76)
rep = s.import_structures("SM-02", "estructuras.csv", mode="replace")  # {"added": n, "refused": [(línea, motivo)]}
s.discontinuities("SM-02", "televiewer")
s.televiewer_sheets("SM-02", "SM-02-televiewer.pdf")
rf.terra.televiewer.fit_sinusoid(azimuts, profundidades, 76.0)        # (profundidad, buzamiento, dirección)
rf.terra.televiewer.mean_pole(planos)
```

## Límites y problemas comunes

* La imagen no se procesa (sin detección de breakouts, sin abertura por la amplitud acústica): RockFace lee lo que
  entrega la empresa de perfilaje.
* La desviación del sondeo aún no se corrige: las estructuras se toman como medidas.

## Cobertura

COVERAGE E16 (imágenes de la pared y tablas de estructuras, el testigo virtual, hojas 1:50 de 8 m), E17 (filas
verificadas, filas con error rechazadas, agregando o reemplazando), E18 (sinusoides, la roseta y la red de Schmidt con
clases de 10°) — RockFace Terra 1.7.0.
