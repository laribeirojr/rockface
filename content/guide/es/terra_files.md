# RockFace Terra: archivos, coordenadas y copias

## Para qué sirve

Traer sondeos a una obra y enviarlos afuera: **CSV** de una hoja de cálculo o de otro programa, **AGS4 / AGS4_BR** (el
formato brasileño de datos geotécnicos de la ABGE 301/2024), el formato abierto **geo-exchange** (`.geo.json`) y los
puntos en **KML** para Google Earth o un SIG; convertir **coordenadas** entre UTM SIRGAS 2000 y latitud–longitud, un
punto o una lista pegada; y guardar **copias de seguridad** fechadas del proyecto.

## Antes de empezar

Una obra en RockFace Terra (vea *RockFace Terra: obras, sondeos, capas y niveles de agua*). La pestaña **Archivos y
copias** trabaja en la obra elegida en la barra; **Coordenadas** no necesita obra.

## Paso a paso

1. **Importar a la obra**:
   * **CSV…** — una fila por sondeo (código, E, N con el huso o el código EPSG — o latitud y longitud —, cota del
     terreno, profundidad, tipo y, si hay, un nivel de agua con su fecha), o una fila por capa (sondeo, techo, base,
     descripción, origen, textura, color, estado, unidad). Nombres de columnas en portugués, inglés o español, con o
     sin acentos; coma, punto y coma o tabulación; punto o coma decimal; UTF-8 o Windows-1252. Un sondeo que ya existe
     se actualiza.
   * **AGS4 / AGS4_BR…** — los grupos PROJ, LOCA, HORN, GEOL, ISPT, WSTG, MONG/MOND y SAMP.
   * **geo-exchange (.geo.json)…** — sondeos y pozos con sus capas, construcción y niveles, y las lecturas de nivel de
     agua por campaña; un archivo importado de nuevo actualiza en vez de duplicar.
   El informe debajo de los botones dice lo creado, actualizado y leído, y cada aviso (una línea omitida y por qué,
   una regla del archivo no cumplida, datos personales en un archivo geo-exchange).
2. **Exportar la obra**: **AGS4_BR (ABGE 301)…**, **geo-exchange…**, **Puntos en KML…**, **Puntos en CSV…**. Deje
   marcado *AGS: texto sin acentos* para un archivo que cumpla la regla del formato (solo ASCII).
3. **Coordenadas**: escriba E, N y el huso y pulse *UTM → latitud, longitud*, o escriba la latitud y la longitud
   (decimal o grados:minutos:segundos, como 23°33'00"S) y pulse *Latitud, longitud → UTM* — el huso viene de la
   longitud. Para muchos puntos pegue uno por línea — "E N huso" o "latitud longitud" — y pulse *Convertir la lista*;
   copie el resultado de vuelta a la hoja de cálculo.
4. **Copias**: *Copiar ahora* copia el proyecto entero, fechado, a la carpeta `backups` a su lado; se guardan las
   diez copias más recientes. Una copia se abre como cualquier proyecto.

## Opciones

| Campo | Qué cambia |
|---|---|
| AGS: texto sin acentos | Marcado: solo ASCII (regla 1 de AGS4); desmarcado: UTF-8, para programas que lo aceptan |
| Huso | 18S–25S y 18N–22N (SIRGAS 2000 / UTM; EPSG 31972–31985) |

## Cómo funciona

* **CSV**: las columnas se reconocen por el nombre (código, E/N, huso y hemisferio, EPSG, latitud/longitud, cota,
  profundidad, tipo, nivel de agua y fecha; o sondeo, techo, base y los campos de la capa). Los puntos de otro huso se
  convierten al huso de la obra; una fila sin código o con E/N fuera del UTM se omite con su número de línea.
* **AGS4_BR**: escrito según las reglas del formato — cada valor entre comillas dobles, líneas terminadas en CR LF, las
  líneas GROUP, HEADING, UNIT y TYPE, PROJ y TRAN con una línea cada uno, cada unidad, tipo y abreviatura declarados
  en UNIT, TYPE y ABBR, los encabezados que añade RockFace (el color y el estado de la capa, la campaña de una lectura)
  declarados en DICT; el SPT con los tres segmentos de 15 cm de la práctica brasileña (ISPT_GTR1–3 golpes,
  ISPT_PTR1–3 penetraciones, ISPT_SWP con el peso del martillo). Los archivos leídos se verifican con las mismas
  reglas.
* **geo-exchange** (esquema 1.1): los sondeos como puntos GeoJSON (longitud, latitud) con las coordenadas escritas y su
  código EPSG, capas, construcción, niveles en la perforación, y las lecturas por campaña con su situación. Al leer se
  hacen las verificaciones que el JSON Schema del formato no puede hacer: profundidades en orden, puntos dentro de
  Brasil, coordenadas escritas a menos de 1 m del punto, ningún dato personal. El esquema del formato lista como
  escritores solo los tres programas de su ecosistema: los archivos que escribe RockFace, con `"app": "rockface"`,
  RockFace los vuelve a leer, pero el validador del propio formato los rechaza mientras no admita otro escritor.
* **KML**: una carpeta por tipo de sondeo, cada punto con su código, tipo, profundidad, cota y coordenadas.
* **Coordenadas**: transversa de Mercator en SIRGAS 2000 (GRS80) por la serie de Krüger (Karney 2011); verificada con
  PROJ.
* **Copias**: la copia en línea de SQLite, consistente con el proyecto abierto; una base de servidor se copia entera a
  un archivo de proyecto.

## Desde un script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.import_csv("puntos.csv"); s.last_report.warnings
s.write_ags("obra.ags")                       # AGS4_BR, ASCII
t = prj.read_ags("otra.ags")                  # una obra nueva con el nombre de su grupo PROJ
s.read_geo_json("red.geo.json"); s.write_geo_json("obra.geo.json")
s.export_kml("obra.kml"); s.export_points_csv("puntos.csv")
rf.utm_to_geo(333624.18, 7394647.52, 23)      # (-23.55, -46.63)
rf.geo_to_utm(-23.55, -46.63)                 # (333624.18…, 7394647.52…, "23S", 31983)
rf.terra.make_backup(prj.raw, keep=10)
```

## Límites y problemas comunes

* Los archivos de los ensayos de campo (GEF, tablas .cpt, .dat y CSV) se leen en la pestaña **Ensayos de campo**
  (*RockFace Terra: ensayos de cono, penetración dinámica, dilatómetro, presiómetro y veleta*); UNI y GeProDo no se
  leen, porque sus especificaciones no son públicas.
* Los datums distintos de SIRGAS 2000, WGS 84 y (desde la 1.12.1) ETRS89 (SAD 69, Córrego Alegre, DHDN) se
  rechazan: conviértalos antes.
* El AGS4 sin acentos pierde los acentos de las descripciones; desmarque la opción cuando el programa que recibe lea
  UTF-8.

## Cobertura

COVERAGE E30 (CSV y copia de seguridad), E31 (geo-exchange), EF9 (conversor UTM SIRGAS 2000), G8 (importación de AGS)
— RockFace Terra 1.5.0.
