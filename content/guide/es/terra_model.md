# RockFace Terra: el terreno y el modelo geológico 3D

## Para qué sirve

Construir el subsuelo de un sitio en tres dimensiones:

* el **terreno**, a partir de puntos de levantamiento, líneas de quiebre y nubes de puntos, bajo los mapas y
  ortofotos del propio sitio;
* el **modelo geológico**, una pila de superficies hecha a partir de los sondeos: el techo de cada unidad hasta el
  fondo del modelo;
* las **salidas**: un sondeo virtual en cualquier punto, secciones cortadas del modelo, los sólidos de cada unidad con
  sus volúmenes, y el modelo en DXF, IFC, LandXML y OBJ.

El modelo se hace a partir de los sondeos cada vez. Un cambio de una capa o del terreno lo cambia.

## Antes de empezar

Un sitio con sondeos que tengan coordenadas, cota del terreno y capas con una **unidad** (AT, AL, SR…). Los puntos de
terreno son opcionales: sin ellos, el terreno se hace con las bocas de los sondeos.

El sitio de ejemplo tiene un levantamiento topográfico, una falla en su modelo y dos etapas de movimiento de tierras.

## Paso a paso — Terreno y mapas

1. Abra la pestaña **Modelo 3D** y luego **Terreno y mapas**.
2. Haga clic en **Importar puntos…** y elija uno o más archivos:
   * texto (CSV, TXT, XYZ, PTS), con o sin títulos, cualquier separador, coma decimal;
   * hojas de cálculo (XLSX, ODS);
   * DXF (puntos, caras 3D, polilíneas 3D y polilíneas a una cota — las polilíneas se vuelven líneas de quiebre);
   * LandXML (los puntos de una superficie, CgPoints y líneas de quiebre);
   * nubes de puntos: PLY ASCII y LAS. Una nube grande se reduce en la malla de **Reducir en una malla de**.
3. Marque o desmarque **Las bocas de los sondeos son puntos del terreno**.
4. En **Mapas y ortofotos**, **Añadir un mapa…** coloca una imagen por el archivo de georreferencia a su lado (.pgw,
   .jgw, .tfw, .wld) o por sus límites `[x0, y0, x1, y1]`. Ajuste la opacidad (0–1); los mapas se dibujan en el orden
   de la tabla.
5. Añada **puntos de interés**: nombre, x, y, tipo (landmark, access, utility, building, water, benchmark, other) y
   notas.
6. Haga clic en **Guardar**. Los mapas y los puntos de interés aparecen también en el **Mapa de los puntos**. **Hoja
   del terreno…** escribe las curvas de nivel con los sondeos y los puntos de interés (PDF, DXF, Word).

## Paso a paso — El modelo geológico

1. Abra **Modelo geológico**.
2. Elija la configuración (vea *Opciones*): la celda de la malla, cómo siguen las capas al terreno, la interpolación,
   un sondeo maestro, los bordes, el fondo, el orden de las unidades y los sondeos a excluir.
3. Añada **fallas** (una línea en planta, el lado hundido, el salto — un valor, o `SAP 1; RO 2` por unidad — y la
   unidad desde la que vale), **superficies de erosión** (puntos y la unidad que rellena el espacio erosionado) y
   **deslizamientos** (un contorno, una superficie de deslizamiento y un desplazamiento).
4. Haga clic en **Construir el modelo**. La tabla muestra el estado de cada sondeo — maestro, compatible,
   incompatible, excluido, sin capas, fuera de los bordes — y su mayor diferencia. Las alertas son la revisión del
   modelo final.
5. El bloque diagrama muestra el modelo visto desde la dirección elegida en **Visto desde**, **Altura** y
   **Exageración**.

## Paso a paso — Salidas

1. Escriba un punto (x, y) y haga clic en **Sondeo virtual**: las capas del modelo allí. **Perfiles en los sondeos
   (CSV)…** escribe las capas del modelo en cada sondeo.
2. **Sólidos y volúmenes**: el volumen de cada unidad. Limítelos con:
   * **Límite del volumen**: `x0 y0 x1 y1 zmín zmáx`;
   * **Desplazamiento vertical**;
   * **Interfaces cortadas por el límite** (desmarque para mantenerlas enteras arriba y abajo);
   * **Unidades visibles**.
3. Exporte con **DXF…**, **IFC…**, **LandXML…** u **OBJ…**.
4. **Planta…** escribe el espesor o el techo de una unidad, o el terreno, en curvas. **Bloque diagrama…** escribe la
   figura del modelo.
5. Una sección puede **cortarse del modelo**: en la configuración de la sección, elija el modelo como fuente
   (`source="model"` en un script).

## Opciones

| Campo | Qué cambia |
|---|---|
| Celda de la malla | El tamaño de las celdas del modelo (0 = unas 40 000 celdas en los bordes) |
| Capas | Siguiendo el terreno: los espesores se interpolan y se apilan bajo el terreno. Horizontales: se interpolan las cotas de los contactos |
| Interpolación | Lineal en los triángulos de los sondeos, con el sondeo más cercano fuera de ellos; o inverso de la distancia |
| Sondeo maestro | Su secuencia de unidades gana donde los sondeos no coinciden |
| Bordes del modelo | El límite del sitio, o la envolvente de los sondeos; con un margen |
| Fondo del modelo | La cota del fondo; vacío = 2 m bajo el final más profundo de los sondeos |
| Orden de las unidades | Unidades que van primero, en este orden |
| Sondeos excluidos | Sondeos dejados fuera del modelo |

## Cómo funciona

* **El modelo del terreno** es una triangulación de los puntos (Delaunay). Las líneas de quiebre se siguen: sus
  vértices y puntos a lo largo de ellas entran en la triangulación.
* **El orden de las unidades** viene de los sondeos: una unidad por encima de otra en un sondeo va primero. Cuando los
  sondeos no coinciden, gana el sondeo maestro; si no, la unidad de menor profundidad media.
* **Cada sondeo** se vuelve una columna de cotas de contacto. Una unidad que falta en un sondeo no tiene espesor allí.
  Una unidad bajo el final de un sondeo toma el espesor del sondeo más cercano que la atravesó.
* **Las superficies** se interpolan en la malla y se mantienen en orden en todas partes. La unidad de la base llega al
  fondo del modelo.
* **Fallas**: los sondeos del lado hundido se devuelven por el salto, las superficies se interpolan y el lado hundido
  se baja de nuevo. El escalón queda en la falla.
* **La erosión** corta todo contacto por encima de su superficie; el espacio erosionado lo rellena su unidad. Un
  **deslizamiento** desplaza el material sobre su superficie de deslizamiento, dentro de su contorno.
* **La revisión del modelo final**: los contactos descritos en cada sondeo contra el modelo en el sondeo, el orden de
  las superficies, sondeos incompatibles y excluidos, sondeos fuera de los bordes.
* **Sólidos**: las celdas de una unidad se vuelven un sólido triangulado cerrado (techo, base y paredes). Su volumen se
  calcula a partir del sólido; la tabla de volúmenes suma el espesor de cada celda.
* **IFC**: IFC4, un elemento geográfico por unidad con un conjunto de caras trianguladas en metros y el color de la
  unidad. **LandXML**: el terreno y el techo de cada unidad como superficies TIN. **DXF**: caras 3D en una capa por
  unidad.

## Desde un script

```python
s = prj.terra_example()
s.import_terrain("levantamiento.csv", replace=True)   # o .xlsx, .ods, .dxf, .xml, .ply, .las
s.set_maps([{"path": "orto.png", "opacity": 0.6}])    # colocada por orto.pgw
s.set_geomodel(mode="terrain", faults=[{"line": [[x0, y0], [x0, y1]], "side": "right", "throws": {"RO": 2.0}}])
m = s.geomodel()                                      # orden, unidades, volúmenes, sondeos, alertas
s.virtual_borehole(x, y)                              # las capas en un punto
s.export_geomodel("modelo.ifc")                       # .dxf, .ifc, .xml (LandXML), .obj
s.geomodel_sheet("bloque.pdf", kind="block", azimuth=225, exaggeration=5)
mm = rf.geomodel.compute(prj.raw, s.id)               # el modelo en sí: contacts_at, solids, along
```

## Límites y problemas comunes

* El modelo es tan bueno como los sondeos: entre sondeos lejanos es una interpolación. Lea las alertas y las
  diferencias de los sondeos.
* Las nubes LAZ no se leen: descomprímalas a LAS antes. No se admiten archivos de georreferencia con rotación.
* No se usan mapas en línea: RockFace funciona sin red.
* Modelos grandes: la celda se aumenta cuando el modelo tendría demasiadas celdas, y una alerta lo dice.

## Cobertura

COVERAGE G3, G4, G15, G16, G17, G18, G19 — RockFace Terra 1.11.0.
