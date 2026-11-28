# RockFace Terra: secciones geológicas y correlación

## Para qué sirve

Dibujar el subsuelo entre los sondeos de un sitio. Una sección:

* pasa **sondeo a sondeo** o a lo largo de un **eje A–A'** con los sondeos proyectados sobre él;
* **correlaciona las unidades** de las capas de sondeo a sondeo, con acuñamientos y lentes;
* dibuja el **terreno**, los **contactos**, el **límite de la investigación** y **varios niveles de agua**;
* añade **fallas**, **interfaces**, **líneas de proyecto**, **estructuras** y **textos**;
* va a una **hoja A3 o A4** con su cajetín, revisiones, banda de estacas, planta y leyenda;
* se escribe en PDF, DXF, Word o DWG, y en CAD a su tamaño real, en metros.

La sección se dibuja a partir de los sondeos cada vez. Un cambio de una capa, una lectura de nivel o la tabla de
unidades la redibuja.


## Antes de empezar

Un sitio con 2 a 20 sondeos, cada uno con su cota del terreno y sus capas. Dé a las capas una **unidad** (AT, AL,
SR…): las unidades son lo que la sección correlaciona. Una capa sin unidad se correlaciona por su código de suelo.

Los sondeos de cono, dilatómetro, presiómetro, penetración dinámica o veleta sin capas se dibujan con el perfil de su
ensayo. No entran en la correlación salvo que usted lo pida.

El sitio de ejemplo tiene dos secciones de verdad conocida:

* **A–A'**, de oeste a este, a través del lente de arcilla y la falla;
* **B–B'**, de sur a norte, a través del canal de arena, con un cono.

## Paso a paso

1. Abra la pestaña **Secciones**. Haga clic en **Nueva sección…** y dele un nombre.
2. En **Sondeos y eje**:
   * marque de 2 a 20 sondeos y ordénelos con **Subir** y **Bajar**;
   * elija **Sondeo a sondeo** (el eje pasa por los sondeos en ese orden) o **Proyectados sobre el eje**;
   * en una sección proyectada, escriba el eje como `x y; x y; …` en las coordenadas del sitio (dos puntos para una
     recta, más para una poligonal). Déjelo vacío para ajustar un eje recto a los sondeos;
   * un sondeo sin coordenadas recibe una **distancia escrita** (`SP-07 85,0; …`).
3. En **Unidades**, la tabla lista las unidades en su orden estratigráfico. Cambie el orden con **Subir** y
   **Bajar** y dé a cada unidad un nombre, un **grupo** geotécnico, un **suelo** del catálogo y un color. **De los
   sondeos** reinicia la tabla.
4. En **Agua, líneas y estructuras**:
   * deje **Niveles de agua (automático)** marcado para los niveles de los sondeos y una línea por campaña de
     monitoreo, o escriba sus propias líneas;
   * añada **interfaces**: un nivel horizontal, el techo de una unidad **de la sección** para editar, o
     **Importar…** una tabla;
   * añada **fallas** con su distancia, buzamiento y salto (un valor, o `SAP 1; RO 2` por unidad);
   * añada hasta 10 **líneas de proyecto**, **estructuras** (un lente cuando da una unidad) y **textos**.
5. En **Hoja**, elija el papel, las escalas (o la exageración), el espaciado de las estacas, el estado, el título y
   qué mostrar.
6. Haga clic en **Aplicar y redibujar**. Lea las **alertas** bajo las pestañas.
7. Cuando la sección se emita, haga clic en **Nueva revisión…**. Escriba qué cambió. Una revisión **final** quita el
   sello PRELIMINAR.
8. Escriba la hoja en **PDF**, **DXF**, **Word** o **DWG**, o la sección a tamaño real con **CAD a tamaño real
   (m)**.

## Opciones

| Campo | Qué cambia |
|---|---|
| Sondeos | Sondeo a sondeo: las distancias son las longitudes entre los sondeos. Proyectados: la distancia es el pie de la perpendicular del sondeo sobre el eje |
| Alertar más allá de | Un sondeo proyectado más lejos del eje que esto se señala |
| Dibujar | Por unidad; por grupo geotécnico (las unidades de un grupo juntas); por suelo (tipo geotécnico) |
| Acuñamiento a | Dónde termina una unidad que falta en el sondeo siguiente: 0,5 = a mitad de camino (un lente); 1 = en ese sondeo (una cuña) |
| Escalas horizontal y vertical | Elegidas por separado. "Ajustar a la hoja" elige la mayor escala estándar que cabe. La exageración es su cociente |
| Exageración | Da la escala vertical a partir de la horizontal |
| Estaca cada | El espaciado de las estacas en la banda (20 m por defecto) |
| Estado | Preliminar (con el sello) o final |
| Mostrar | Tramas, colores, niveles de agua, N del SPT, qc del cono, planta, banda de estacas, leyenda, contactos inferidos discontinuos, distancias al eje |

Estilos de línea: **continua**, **inferida** (discontinua), **límite** (trazo y punto) y **proyecto** (gruesa).

## Cómo funciona

* **El orden de las unidades.** Una unidad por encima de otra en un sondeo va primero. Cuando los sondeos no
  coinciden, va antes la de menor profundidad media, y una alerta lo dice. La tabla de unidades, cuando usted la ha
  definido, va primero.
* **La correlación.** Cada sondeo se vuelve una columna de cotas de contacto. Una unidad que falta en un sondeo no
  tiene espesor allí. Entre dos sondeos los contactos se interpolan linealmente, así que el orden de las unidades se
  mantiene en todas partes.
  * Una unidad presente en un sondeo y ausente en el siguiente se acuña a la fracción del camino elegida.
  * La unidad del techo se adelgaza hasta el terreno.
* **Sondeos que terminaron antes.** Una unidad bajo el final de un sondeo toma el espesor del sondeo más cercano que
  la atravesó. Solo se dibuja por encima del **límite de la investigación**, la línea por los finales de los
  sondeos.
* **Fallas.** Los contactos bajo la unidad fallada se interpolan a cada lado hacia el otro sondeo devuelto por el
  salto, así que el escalón queda en la falla. Una falla inclinada se desplaza con la profundidad.
* **Las interfaces con unidad** se vuelven el techo de esa unidad entre sus extremos. Se mantienen entre los
  contactos de arriba y de abajo, y una alerta dice cuánto se movieron.
* **La hoja.**
  * El dibujo a la izquierda, con las cotas a ambos lados.
  * La banda debajo: estaca, distancia y cota del terreno en cada sondeo.
  * La columna a la derecha: la planta con el eje y el norte, la leyenda (cada unidad con γ, φ', c' y su del
    catálogo), las revisiones y el cajetín.
* **CAD a tamaño real.** La sección en metros: x es la distancia a lo largo del eje e y la cota. Cada elemento va en
  su capa.

## Desde un script

```python
s = prj.terra_example()
s.set_section("C-C'", holes=["SP-01", "SP-02", "SP-03"], mode="projected", axis=[[x0, y0], [x1, y1]],
              units=[{"code": "AT", "group": "Relleno"}, {"code": "AL", "group": "Suelos blandos"}],
              faults=[{"name": "F1", "d": 120.0, "throws": {"SAP": 1.0, "RO": 2.0}}])
m = s.section_model("C-C'")              # orden, contactos, regiones, niveles, alertas
s.section_table("C-C'")                  # por sondeo: distancia, distancia al eje, terreno, final, techo de cada unidad
itf = s.section_interface("C-C'", "SAP") # el techo de SAP, para editar y devolver en interfaces=[…]
s.section_revision("C-C'", "Primera emisión", final=True)
s.section_sheet("C-C'", "c.pdf")         # .pdf, .dxf, .docx o .dwg
s.section_cad("C-C'", "c_cad.dxf")       # tamaño real, metros
rf.sections.interface_level(15.0, 0, 300)
```

## Límites y problemas comunes

* La correlación es una sugerencia a partir de las capas. Revísela y edite la tabla de unidades, las interfaces y las
  fallas: quien decide es el geólogo.
* Dos sondeos a la misma distancia se superponen. Una escala horizontal mayor o una distancia escrita los separa.
* Una exageración grande hace que las pendientes parezcan empinadas. La hoja dice la exageración junto a las escalas.
* El DWG necesita el ODA File Converter gratuito, como los perfiles.

## Cobertura

COVERAGE E20, E21, E22, G12, G13, G14, GX1, GX2, GX3, GX4, GX5 — RockFace Terra 1.10.0.
