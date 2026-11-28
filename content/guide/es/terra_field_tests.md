# RockFace Terra: ensayos de cono, penetración dinámica, dilatómetro, presiómetro y veleta

## Para qué sirve

Registrar, importar e interpretar los ensayos de campo además del SPT:

* el **cono** (CPT y CPTu, con sus ensayos de disipación);
* la **penetración dinámica** (DPL, DPM, DPH, DPSH-A y DPSH-B);
* el **dilatómetro de Marchetti** (DMT);
* el **presiómetro de Ménard** (PMT);
* la **veleta** (VT).

De cada ensayo usted ve sus parámetros, su hoja (PDF, DXF o Word), el perfil de suelo que da, y su documentación y
sus anexos. Los archivos GEF y AGS y las tablas de texto u hoja de cálculo de los equipos se leen directamente.

## Antes de empezar

Una obra con un punto de ensayo. Los tipos CPT, DPT, DMT, PMT y VT están en **Nuevo sondeo**. Un sondeo (SP, SM)
también puede tener cualquiera de estos ensayos. Para las tensiones, indique la profundidad del agua o lea un nivel
de agua en el sondeo. Dé pesos unitarios a los suelos de la obra (pestaña **Suelos**); sin ellos, el cono estima el
suyo.

## Paso a paso

1. Elija el punto en la lista y abra **Ensayos de campo → Lecturas e interpretación**. Aparece el ensayo del tipo del
   punto; **Ensayo** cambia a otro.
2. Escriba las lecturas o traiga un archivo con **Importar archivo…**:
   * un **GEF** de cono (o de sondeo: sus capas);
   * una tabla **CSV**, **TXT**, **.cpt**, **.dat** o **XLSX**. Las columnas se reconocen por sus títulos en seis
     idiomas, y las unidades por el título ("qc (kPa)", "fs [kg/cm2]").
3. **Guardar**. La interpretación se rehace, las verificaciones aparecen debajo y la hoja se dibuja a la derecha.
   Cambie la **Clasificación**, la **Profundidad del agua** o el **Nkt** y los resultados siguen.
4. **Hoja (PDF)…**, **Hoja (DXF)…**, **Hoja (Word)…** y **GEF…** escriben las salidas.
5. Abra **Perfil de suelo**. Elija de dónde viene el perfil y la capa más delgada, y pulse **Leer el perfil**.
   **Usar como capas** escribe el perfil como las capas del sondeo, marcadas *interpretado*. Donde se superpone a una
   capa existente, su descripción se conserva.
6. Abra **Documentación y anexos**. Complete el geólogo, la fecha, el equipo, el operador, el tiempo, la
   documentación geológica y las notas, y anexe fotografías y documentos. Luego pulse **Guardar documentación**.
7. Varios GEF a la vez entran en la obra por **Archivos y copias → GEF (conos y sondeos)…**.
8. Una base de sondeos SEP3 (el formato de los servicios geológicos alemanes, un archivo de Microsoft Access `.mdb`
   o `.accdb`) entra en la obra por **Archivos y copias → Base SEP3 (.mdb, .accdb)…**: cada sondeo con su posición,
   cota, profundidad final y fechas, sus capas (el código de petrografía como material, con sus texturas, y la
   estratigrafía como unidad; los demás códigos y las subcapas guardados con cada capa) y sus lecturas de agua
   subterránea. Lo que no pudo leerse (un sistema de coordenadas desconocido, coordenadas Gauss-Krüger) se lista.

## Opciones

| Campo | Qué cambia |
|---|---|
| Clasificación | Normalizada (Robertson 1990/2009, por Ic), no normalizada (Robertson 1986 en las nueve zonas de 2010) o ninguna (el perfil por los cambios de qt) |
| Profundidad del agua | La profundidad del agua bajo el terreno para u₀; negativa cuando el agua está sobre el terreno (artesiano) |
| Nkt | El factor de cono de su = (qt − σv0)/Nkt (14 por defecto) |
| Relación de áreas a | El a del cono en qt = qc + u₂(1 − a) |
| Categoría DPT | DPL, DPM, DPH, DPSH-A o DPSH-B: el martillo, la caída, el cono y las varillas y la cabeza por defecto |
| Capa más delgada | Las capas más delgadas que esto se unen a su vecina en el perfil |

## Cómo funciona

* **CPTu**: qt, Rf, Qt1, Fr, Bq, e Ic con el exponente n por iteración (Robertson & Wride 1998; Robertson 2009). Las
  zonas normalizadas son 1–9, con los límites de las zonas 1, 8 y 9 marcados A CONFERIR. También se dan:
  * γ estimado por Rf y qt (Robertson & Cabal 2010) cuando no hay peso unitario;
  * su = qn/Nkt, OCR = 0,33 Qt1;
  * Dr = √(Qtn/350) y φ' = 17,6 + 11 log Qtn (Kulhawy & Mayne 1990);
  * el N60 equivalente (Robertson 2012).

  La **disipación** da t50 y ch = 0,245 r²√Ir/t50 (Teh & Houlsby 1991).
* **DMT** (Marchetti 1980; TC16 2001): p0 y p1 a partir de A y B corregidos por ZM, ΔA y ΔB; ID, KD, ED y el material
  por ID. K0, OCR y cu para ID < 1,2; φ' para ID > 1,8; M = RM·ED.
* **PMT**: el tramo pseudoelástico donde el volumen crece menos por kPa, y EM = 2,66 (Vs + Vm) Δp/ΔV. La presión
  límite es donde la cavidad se duplica, por la recta de 1/V; la presión de fluencia está al final del tramo. Las
  lecturas brutas se corrigen por la membrana y la compresibilidad del sistema.
* **DPT**: rd = M·g·h/(A·e) y la fórmula holandesa qd = rd·M/(M + M'), con M' la cabeza y las varillas hasta el
  intervalo.
* **Veleta**: su = T/(πD²(H/2 + D/6)), su remoldeado y la sensibilidad. El μ de Bjerrum se aplica cuando se da el
  índice de plasticidad.
* **Perfiles**: el cono por sus zonas, el dilatómetro por su material, y el SPT, el DPT o el PMT por segmentación
  binaria del logaritmo de sus valores.

## Desde un script

```python
s = prj.terra_site("ILLUSTRATIVE Terra site")
res = s.field_results("CPT-08", water_m=-0.3)            # filas de qt, Rf, Ic, zona, su, Dr, φ', N60…
s.soil_profile("CPT-08", water_m=-0.3, apply=True)        # las capas por el cono
s.set_dmt("DMT-X", depth=[1.0, 1.2], A=[150, 170], B=[420, 460])
s.import_gef("CPT-11.gef"); s.export_gef("CPT-01", "CPT-01.gef")
s.import_table("DPT-02", "dpt.xlsx", "dpt", category="DPSH-B")
s.field_sheets("CPT-08", "CPT-08.pdf", scale=100)
rf.insitu.dissipation(tiempos_s, u_kpa, u0=40.0)
```

## Límites y problemas comunes

* Las zonas 1, 8 y 9 y los valores de PMT y DPT de las normas pagas (ISO 22476-2 y -4, NF P94-110) están marcados
  A CONFERIR.
* Un punto sin nivel de agua calcula u₀ = 0. Escriba la profundidad del agua o lea el nivel.
* Los sistemas de GEF que no son códigos EPSG (el RD neerlandés, 31000) dejan el punto sin coordenadas. Ubíquelo en
  el mapa o indique su EPSG.
* Los archivos UNI y GeProDo no se leen, porque sus especificaciones no son públicas.
* SEP3: las coordenadas ETRS89 / UTM se ubican; las coordenadas Gauss-Krüger (DHDN) necesitan un cambio de datum y
  quedan fuera — conviértalas antes a ETRS89 / UTM. Los nombres de campo distintos de los de la documentación SEP3
  se indican en la correspondencia de `import_sep3` (script). La lectura se comprobó en tablas con la estructura
  SEP3, aún no en una base de un servicio geológico.

## Cobertura

COVERAGE G6 (ensayos de campo con datos adicionales), G7 (anexos y documentación geológica), G9 (GEF, tablas .cpt,
bases SEP3 desde la 1.12.1; UNI y GeProDo no leídos), G11 (perfiles de suelo a partir de un sondeo, CPT, SPT, DPT,
PMT o DMT) — RockFace Terra 1.9.0 y 1.12.1.
