# RockFace Terra: IA en las cajas de testigos, las imágenes de pozo y los perfiles escaneados

## Para qué sirve

Leer una caja de testigos, marcar los planos en una imagen de pozo o las capas de un perfil antiguo en papel lleva
horas, y es el mismo trabajo sondeo tras sondeo. Tres asistentes hacen la primera lectura y dejan la decisión en
usted: cada propuesta trae su confianza, las seguras ya marcadas, las dudosas mostradas pero sin marcar. Lo que usted
acepta se guarda; lo que marca y desmarca enseña al asistente de la obra, para que se ajuste a sus fotos e imágenes.

## Antes de empezar

* **Cajas de testigos**: una foto por caja con su intervalo (**Roca → Cajas**), el testigo en canaletas, la fila de
  arriba primero y de izquierda a derecha, en una caja de color distinto al del testigo. Se leen las maniobras
  registradas que cubren las fotos; las partes de una caja fuera de toda maniobra registrada se leen como maniobras
  propias.
* **Imágenes de pozo**: la imagen de la pared del sondeo (**Roca → Televiewer**), con el borde izquierdo en el norte.
  Un sondeo desviado usa su registro de desviación; un sondeo inclinado recto, su inclinación y su azimut.
* **Perfiles escaneados**: una columna de perfil escaneado en el *Diseñador de perfiles*, registrada en sus
  profundidades.
* Todo corre en el procesador del computador en segundos; no hace falta tarjeta gráfica ni internet.

## Paso a paso

1. **Roca → Cajas → Leer las fotos (IA)…**
   * La tabla de arriba tiene una fila por maniobra: recuperación, RQD y fracturas por metro leídos de las fotos,
     junto a los valores registrados, y la confianza.
   * Haga clic en una maniobra: la tabla de abajo lista sus rupturas y la foto las muestra, en verde cuando se usan,
     en ámbar cuando se dejan fuera. Marque o desmarque una ruptura y los valores de la maniobra se recalculan.
   * Marque las maniobras que se conservan y haga clic en **Aceptar los marcados**: las maniobras reciben la longitud
     recuperada y los trozos, y las rupturas pasan a ser discontinuidades del origen *photo*.
2. **Roca → Televiewer → Proponer sinusoides (IA)…**
   * Cada plano propuesto tiene su profundidad, el tipo (fractura: un trazo oscuro; estratificación o contacto: un
     escalón de brillo), el buzamiento y la dirección aparentes en la imagen, el buzamiento y la dirección de
     buzamiento **reales**, y la confianza.
   * La imagen muestra los marcados en verde y los demás discontinuos en ámbar. **Aceptar los marcados** los añade a
     las discontinuidades del televiewer.
3. **Diseñador de perfiles → una columna de perfil escaneado → Marcar capas… → Proponer las marcas (IA)**: marcas
   con el nombre "?" donde la columna cambia de color o de textura o la cruza una línea; doble clic en una marca de la
   lista para quitarla, clic en la imagen para añadir una, y póngales nombre antes de **OK**.
4. **Aprender de mis elecciones (esta obra)**, marcado por omisión: las rupturas y los planos que usted conservó y
   rechazó se guardan en la obra y los pesos del asistente se ajustan de nuevo. Cada obra aprende por su cuenta.

## Cómo funciona

* **Rupturas**: el testigo se separa de la caja por el color (la caja se lee en el borde de la foto). A lo largo de
  cada canaleta, cada píxel se compara con la mediana de su fila: una fractura es un trazo oscuro y fino que cruza
  casi todo el testigo, también cuando es oblicua; un poro o una vena que cruza solo una parte no lo es. La parte del
  testigo cruzada y lo oscura que es dan la confianza. Donde falta testigo, se ve la caja: es testigo perdido.
* **RQD** es la suma de los trozos de 10 cm o más sobre la longitud de la maniobra (Deere 1964); los límites de la
  maniobra cortan los trozos. La recuperación es el testigo presente sobre la longitud de la maniobra.
* **Planos**: el trazo de un plano en la pared es una sinusoide, z(θ) = z0 + A·cos(θ − φ). La imagen se suma a lo
  largo de cada sinusoide candidata; donde una destaca del ruido de la propia imagen se propone un plano, que luego se
  ajusta por mínimos cuadrados al píxel más oscuro (o de mayor escalón) de cada columna. El buzamiento aparente es
  atan(2A / diámetro).
* **Actitud real**: el polo del plano se gira del sistema del sondeo (su eje y el norte, o el lado alto, alrededor de
  él) al geográfico, con la inclinación y el azimut del sondeo en esa profundidad. En un sondeo vertical, las actitudes
  aparente y real son iguales.
* **Marcas**: se comparan el color y la textura de las filas de arriba y de abajo de cada fila; un cambio, o una
  línea oscura que cruza la columna, da una marca.
* **Aprendizaje**: la confianza es una función logística de las características de cada propuesta. Las elecciones de
  la obra ajustan pesos nuevos, tirados hacia los de por omisión cuando son pocas, para que unas pocas elecciones no
  los deshagan.

## Lo que se comprobó

En fotos, imágenes y perfiles sintéticos de verdad conocida (en el programa: `rf.terra_coreai.evaluate`):

| Asistente | Resultado |
|---|---|
| Rupturas en las fotos de cajas (20 cajas) | precisión 0,99, exhaustividad 0,99; RQD a 0,2 puntos (mediana), 2,2 puntos (90 %) |
| Fracturas débiles (contraste del 60 %, 20 cajas) | exhaustividad 0,74 con los pesos por omisión, 0,85 tras seis cajas de elecciones; RQD a 3,5 y luego 2,4 puntos (mediana) |
| Planos en las imágenes (6 imágenes, 48 planos) | todos hallados, ninguno falso; buzamiento a 0,15° (mediana), dirección a 0,6° |
| Marcas en perfiles escaneados (10 perfiles, 44 contactos) | precisión y exhaustividad 0,98 |

Son datos sintéticos: en fotos e imágenes reales, los asistentes parten de estos pesos y mejoran con sus elecciones.

## Desde un script

```python
from PIL import Image
s = prj.terra_example()
A = rf.terra_coreai
rgb, truth = A.synthetic_box(1, top=15.13)             # an ILLUSTRATIVE box photo with its truth
Image.fromarray(rgb).save("box1.png")
s.set_box_photos("SM-02", [{"box": "1", "top_m": 15.13, "base_m": 18.13, "path": "box1.png"}])
props = s.runs_from_photos("SM-02")
for p in props:
    print(p["top_m"], p["base_m"], p["recovery"], p["rqd"], p["logged"])
s.apply_runs_from_photos("SM-02", props)
img, _truth = A.synthetic_image(2, top=8.0, base=12.0)  # an ILLUSTRATIVE wall picture
Image.fromarray(img).save("wall.png")
s.televiewer_image("SM-02", "wall.png", 8.0, 12.0, 96.0)
planes = s.planes_from_image("SM-02")
s.apply_planes("SM-02", [p for p in planes if p["use"]], all_proposals=planes)
print(rf.true_attitude(40, 200, 35, 70))                # apparent → true in a hole at 35° toward 070°
```

## Límites y problemas comunes

* Las rupturas mecánicas (de la perforación o la manipulación) y las fracturas naturales se ven iguales en una foto:
  desmarque las que sabe que son mecánicas. El RQD de las fotos es una primera lectura, no sustituye al registro.
* Una caja de color parecido al del testigo, testigo mojado con reflejos o sombras fuertes dificultan hallar el
  testigo; fotografíe las cajas planas, con luz pareja.
* Imágenes: el borde izquierdo debe ser el norte (o el lado alto, en un script). No se proponen planos muy empinados
  (más de 80°).
* Las marcas de los perfiles escaneados hallan cambios de color, de textura y líneas, no el significado de las capas:
  póngales nombre.

## Cobertura

Innovación de Terra TI4 — RockFace Terra 1.21.0.
