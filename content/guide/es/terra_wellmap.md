# RockFace Terra: mapa de sondeos y SIG

## Para qué sirve

Los sondeos de una obra suelen mostrarse en planta: dónde está cada boca, hacia dónde va un sondeo desviado y qué
hay alrededor — caminos, lotes, arroyos, un levantamiento antiguo. El **mapa de sondeos** dibuja los sondeos en
planta sobre los mapas base, en el sistema de coordenadas de la obra, y escribe el mapa y los sondeos en los formatos
que leen los programas de SIG y de CAD: la ubicación de los sondeos en shapefile, MapInfo y KML, el mapa en PDF
georreferenciado o en imagen con su archivo de georreferencia, y las curvas de un sondeo en archivo LAS.

## Antes de empezar

* Los sondeos necesitan sus coordenadas (este y norte), de los sondeos o de una tabla de bocas (vea *Tablas de
  datos*). Los sondeos desviados necesitan sus registros de desviación.
* Abra el mapa con **Tablas → Mapa de sondeos…**.
* Los sistemas de coordenadas necesitan el paquete `pyproj`, que viene con el extra `formats` (`pip install
  "rockface[formats]"`).

## Paso a paso

1. **Sistema de coordenadas…** (arriba). El sistema de la obra es SIRGAS 2000 / UTM por omisión, por el código EPSG
   de la obra. Escriba un código EPSG o parte de un nombre, como `31983` o `UTM zone 23S`, y elíjalo en la lista.
   También se acepta un texto WKT o PROJ.
2. Pestaña **Mapa**:
   * la página, su tamaño y orientación, los márgenes y el título (`{site}` pone el nombre de la obra);
   * los **límites**: de los sondeos, con un margen en porcentaje, o escritos (X e Y mínimos y máximos);
   * **trayectorias desviadas**: la trayectoria de cada sondeo en planta, por su registro de desviación, que termina
     en un pequeño círculo en el fondo del sondeo; sin ellas, solo las bocas;
   * el **símbolo**, su tamaño y color; o un **esquema** (vea *Diseñador de perfiles*) y el valor que lee, como el
     tipo de sondeo o una columna de una tabla de bocas, para dar a cada sondeo su símbolo, color y tamaño;
   * dos **etiquetas** junto a cada boca: el ID del sondeo, la cota, la profundidad final, el tipo o cualquier
     columna de una tabla de bocas;
   * la **cuadrícula** con sus coordenadas, la **flecha norte** y la **barra de escala**;
   * los **mapas base** y los **mapas y ortofotos** mostrados u ocultos.
3. Pestaña **Sondeos mostrados**: desmarque un sondeo para ocultarlo en el mapa.
4. Pestaña **Mapas base**:
   * **Añadir un archivo vectorial…**: shapefiles (`.shp` con su `.dbf` y `.prj`), DXF, KML y KMZ, GPX, MapInfo
     MIF/MID y E00 sin compresión. Se leen puntos, líneas y polígonos con sus atributos.
   * El sistema del propio archivo (su `.prj`, o longitud y latitud en WGS 84 para KML, GPX y MIF) se usa para
     reproyectarlo al sistema de la obra. Un archivo sin sistema se toma como de la obra cuando está cerca de los
     sondeos; si no, RockFace pregunta en qué sistema está.
   * Cada capa tiene el color y el grosor de línea, el relleno de los polígonos, una etiqueta de los puntos tomada
     de uno de sus atributos, y se muestra u oculta con su marca.
   * **Añadir una página PDF…**: una página con georreferencia (un PDF geoespacial) se recorta en el área del
     mapa y se añade a los mapas y ortofotos de la obra, en su lugar; una página común se sitúa por las coordenadas
     de sus esquinas, que usted escribe. Las imágenes con archivo de georreferencia se añaden en
     **Mapas y ortofotos** (vea *El terreno y el modelo geológico 3D*).
5. **Exportar**:
   * **PDF**: vectorial y georreferenciado (un PDF geoespacial que los programas de SIG sitúan en el mapa); **PDF
     (imagen)**: la página como imagen, también georreferenciada;
   * **DXF**, **DWG**, **SVG**, **EPS**, **EMF**: la hoja como dibujo;
   * **PNG**, **JPEG**, **TIFF**, **BMP**, **GIF**: solo el área del mapa, a la resolución elegida, con su archivo de
     georreferencia (`.pgw`, `.jgw`, `.tfw`…) y su `.prj`, para que un programa de SIG la sitúe;
   * **SHP**: las bocas con sus atributos y las trayectorias en un segundo archivo (`_paths.shp`), en el sistema de la
     obra; **MIF**, **KML**, **KMZ**: lo mismo en WGS 84.
6. Un mapa también puede ir en un perfil: en el *Diseñador de perfiles*, la pestaña **Dibujo**, **Añadir → Mapa de
   sondeos** dibuja el mapa en un recuadro del encabezado o del pie, con el sondeo del perfil marcado en rojo.
7. **Tablas → Exportar → Sondeo como LAS 2.0…** escribe las columnas numéricas de un sondeo de una tabla de
   profundidad como archivo LAS, para programas de análisis de perfiles.
8. **Elegir sondeos** y luego haga clic en los sondeos de una sección en orden en el mapa (otro clic quita uno);
   **Hacer una sección de perfiles…** los abre en *Secciones de perfiles, 3D y archivos de proyecto*.

## Cómo funciona

* El mapa tiene la misma escala en los dos ejes. La barra de escala y la razón 1:N son las de la página impresa.
* La trayectoria en planta es el desplazamiento horizontal del sondeo por su registro de desviación (curvatura
  mínima por omisión): un sondeo de 60 m inclinado 30° de la vertical llega a 30 m de su boca.
* La reproyección va del sistema del archivo al de la obra con PROJ. Una **malla de cambio de datum** (un archivo
  NTv2 `.gsb`) puede darse en un script para datums antiguos; sus desplazamientos se aplican camino a WGS 84.
* Un archivo de georreferencia guarda seis números: el ancho del píxel, dos rotaciones (cero), la altura del píxel
  (negativa) y el centro del píxel de la esquina superior izquierda.
* El PDF geoespacial guarda las esquinas del área del mapa en latitud y longitud, con el sistema de la obra, para
  que un programa de SIG sitúe la página.

## Desde un script

```python
s = prj.terra_example()
print(s.crs())                                   # EPSG:31983
s.add_basemap("caminos.shp")                     # reproyectado por su .prj
s.add_basemap("lotes.dxf", crs="EPSG:31983", fill="#e8efe0")
s.write_map("mapa.pdf", label2="elevation")      # PDF geoespacial
s.write_map("mapa.png", dpi=300)                 # con mapa.pgw y mapa.prj
s.write_holes("sondeos.shp")
s.write_las("Logs", "SP-01", "SP-01.las")
print(rf.transform_points([(-46.5, -23.5)], "EPSG:4326", s.crs()))
```

## Límites y problemas comunes

* No se leen archivos E00 comprimidos: exporte la cobertura sin compresión.
* Se omiten textos, arcos, rectángulos y elipses de MIF; se leen puntos, líneas, polilíneas y regiones.
* Un archivo sin sistema lejos de los sondeos no puede situarse hasta que indique su sistema.
* Un PDF geoespacial se sitúa por las esquinas del área del mapa; un mapa muy girado se sitúa por su rectángulo
  envolvente.
* Los mapas base se guardan en el proyecto. Un shapefile grande agranda el proyecto.

## Cobertura

COVERAGE ST21, ST22, ST23, ST24 — RockFace Terra 1.19.0; ST25 — 1.20.0.
