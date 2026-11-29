# RockFace Terra: de lo somero a lo profundo

## Para qué sirve

Un proyecto puede reunir los sondeos de una investigación geotécnica y los pozos de un campo petrolero. Esta página
los junta, para que lo que la suite hace por unos sirva a los otros:

* los sondeos y pozos de la obra van al **registro de pozos** con sus trayectorias, y los otros pozos del proyecto
  alrededor de la obra se listan en las coordenadas de la obra;
* la **roca** de un sondeo rotativo o mixto se describe en **Petro**, como una muestra de testigo de su pozo;
* las **fotografías de las cajas** van al **Atlas** como fotografías del testigo y se convierten en una tira de
  testigo en **MC**;
* las curvas de **MC** (rayos gamma, resistividad… de un archivo LAS) quedan **junto al SPT** en una tabla de Terra y
  en un diseño de perfil, y el N del SPT va a MC junto a los perfiles;
* los sondeos y los pozos alrededor de la obra van juntos al **3D**;
* los sondeos se escriben en **DIGGS 2.6** (y se leen archivos DIGGS), **IFC 4.3**, **WITSML 1.4.1.1** y en un
  manifiesto **OSDU**.

Las preguntas sobre los sondeos («¿qué sondeos tienen N > 30 por encima de 5 m?») están en **Explorer → Sondeos**
(*RockFace Explorer: los sondeos*).

## Antes de empezar

* Una obra con sondeos que tengan posición (y, para las trayectorias, profundidad final, inclinación o levantamiento).
* Para la roca en Petro: una capa de roca (textura *roca* u origen RO); las maniobras y sus cajas, de la pestaña
  **Roca** (*RockFace Terra: sondeos rotativos y mixtos*), completan los números de testigo y de caja y la
  recuperación y el IQR.
* Para las cajas: las fotografías de las cajas del sondeo (**Roca → Cajas**).
* Para los perfiles junto al SPT: un archivo LAS del sondeo, o el pozo del sondeo ya con curvas en MC.
* Para los pozos alrededor de la obra: pozos del proyecto con latitud y longitud (y, para el 3D, una trayectoria).

## Paso a paso

1. Abra un sondeo en la pestaña **Sondeo** y pulse **De lo somero a lo profundo…**.
2. **Poner los sondeos en el registro**: cada sondeo y pozo de la obra se convierte en un pozo llamado «<obra>
   <sondeo>», con su latitud y longitud y su trayectoria (el levantamiento del sondeo, o su inclinación y azimut; el
   datum es la cota del terreno). La tabla muestra, para cada uno, sus perfiles, descripciones, imágenes y
   trayectoria. **Sacarlos** deshace el vínculo (los pozos y lo que cuelga de ellos se mantienen).
3. **Pozos a menos de**: los otros pozos del proyecto alrededor de la obra, del más cercano al más lejano, con su
   distancia, profundidad y perfiles.
4. **Describir la roca en Petro**: cada capa de roca del sondeo se convierte en una descripción — testigo, entre las
   profundidades de la capa, las maniobras y cajas que cubre, su color y descripción y, en las observaciones, la
   recuperación, el IQR, la fracturación, la alteración y la coherencia de las maniobras. Pulsado de nuevo, se
   actualiza la misma descripción.
5. **Cajas al Atlas y a MC**: cada fotografía de caja va al Atlas sobre la descripción de roca que más solapa; las
   cajas se convierten en una tira de testigo en MC, con los canales de cada caja encontrados y puestos uno tras
   otro.
6. **Importar un archivo LAS…** pone sus curvas en el pozo del sondeo en MC. **SPT a MC** escribe allí el N como una
   curva, un valor a la profundidad de cada ensayo.
7. **Los perfiles junto al SPT** hace una tabla de profundidad con el N del SPT y las curvas de MC de los pozos de
   todos los sondeos, y un diseño de perfil con la profundidad, la litología, el N y las curvas lado a lado (ábralos
   en **Tablas** y en **Tablas → Diseñador de perfiles…**).
8. **Sondeos y pozos en 3D (VTK)…**: los sondeos con su litología, N y las curvas de la tabla, y los pozos alrededor
   de la obra a lo largo de sus trayectorias con sus curvas, para ParaView y otros programas 3D. Un archivo al lado
   indica qué línea es cada sondeo o pozo.
9. **Intercambio**: **DIGGS 2.6…**, **Leer DIGGS…**, **IFC 4.3…**, **WITSML…** (una carpeta) y **OSDU…**.

## Cómo funciona

* **DIGGS 2.6** (Data Interchange for Geotechnical and Geoenvironmental Specialists): un Borehole por sondeo con su
  punto de referencia y su línea central en el SRC de la obra, un sistema de referencia lineal a lo largo de ella en
  metros, las fechas, la profundidad total, la finalidad y los encuentros de agua; las capas como un LithologySystem
  (clasificación, descripción, color, las dos texturas como constituyentes, el estado, el origen); cada SPT como un
  Test con su N y sus tramos (golpes y penetración de cada uno). El lector lleva las longitudes de las unidades del
  archivo (pies, pulgadas) a metros, una posición geográfica al SRC de la obra (latitud primero, salvo que el archivo
  rotule sus ejes de otro modo; una latitud de más de 75° se informa) y crea o actualiza los sondeos.
* **IFC 4.3 ADD2**: un IfcSite situado por un IfcMapConversion en el SRC proyectado de la obra; cada sondeo un
  IfcBorehole con su trayectoria como eje, la profundidad del agua en Pset_BoreholeCommon y la finalidad en
  Pset_GeotechnicalAssemblyCommon; cada capa un IfcGeotechnicalStratum (SOLID) — un tubo fino a lo largo del sondeo,
  coloreado por su textura — con su color y textura en Pset_GeotechnicalStratumCommon y la mediana del N de sus
  ensayos en Pset_SolidStratumCapacity, agregado a su sondeo.
* **WITSML 1.4.1.1**: para cada sondeo el pozo, el wellbore, la trayectoria (sus estaciones), un log con el N del SPT
  y las curvas de una tabla de profundidad, y un mud log con las capas como intervalos geológicos.
* **OSDU**: un manifiesto con un Well y un Wellbore por sondeo y los componentes WellboreTrajectory, WellLog (el SPT)
  y WellboreMarkerSet (los techos de las capas); los datos de cada uno van en sus propiedades de extensión. Las
  versiones de los esquemas están en el programa: compruébelas con la plataforma antes de la ingesta.
* El norte y el este de los pozos se suman a la cuadrícula de la obra tal cual: no se aplica la convergencia de los
  meridianos, que solo pesa a kilómetros de distancia.

## Qué se comprobó

* **DIGGS**: el archivo de la obra sintética ILUSTRATIVA (36 sondeos, 117 capas, 330 SPT con sus tramos y los
  encuentros de agua) validado con el esquema DIGGS 2.6; leído de vuelta en otra obra, cada posición, profundidad,
  capa, SPT y lectura de agua volvió igual. Un ejemplo publicado con el esquema DIGGS, en pies y con la longitud
  primero, se leyó en metros en el lugar correcto.
* **IFC**: el archivo de la misma obra comprobado por un kit de IFC independiente con el esquema IFC 4.3 ADD2 y sus
  reglas (ningún problema), y la geometría de las 117 capas construida por él.
* **WITSML y OSDU**: leídos de vuelta por RockFace (estaciones, intervalos, curvas); toda referencia del manifiesto
  OSDU apunta a un registro de él. Ninguno se comprobó con los validadores de las propias plataformas.
* **Petro, Atlas y MC**: las descripciones se actualizan, no se duplican, cuando se hacen de nuevo; cada fotografía de
  caja cae en la descripción que solapa; el N en MC es el N de cada ensayo, a su profundidad.

## Desde un script

```python
s = prj.terra_example()
s.link_wells()
print(s.well_links()[0])
for w in s.wells_near(10000):
    print(w["well"], round(w["distance_m"]), w["logs"])
print(s.describe_rock("SM-02"))
s.import_hole_las("SM-02", "SM-02.las")
t = s.logs_table()
s.logs_design(t.name)
s.spt_to_mc("SP-05")
s.write_deep_vtk("sondeos_y_pozos.vtk", table=t.name)
s.write_diggs("obra.diggs.xml")
s2 = prj.read_diggs("otra_obra.xml")
s.write_ifc("obra.ifc")
s.write_witsml("carpeta_witsml")
s.write_osdu("obra.osdu.json")
```

`rf.terra_deep` tiene las piezas (`link`, `wells_near`, `describe_rock`, `boxes_to_atlas`, `logs_table`, `to_mc`,
`write_vtk`, `write_diggs`, `read_diggs`, `write_ifc`, `write_witsml`, `osdu_manifest`).

## Límites y problemas comunes

* Solo los sondeos y pozos (SP, SM, SR, ST, PI, PM, PZ, PMV, PP) van al registro y a DIGGS, IFC, WITSML y OSDU; los
  ensayos de penetración e in situ (CPT, DMT…) quedan en Terra.
* DIGGS tiene muchos más objetos (muestras, ensayos de laboratorio, sondeos CPT…): el lector toma los sondeos, la
  litología, los SPT y los encuentros de agua, y deja el resto.
* Las capas del IFC siguen el sondeo: no son las unidades del modelo 3D (estas van al IFC desde la página del modelo
  3D).
* Un pozo sin latitud y longitud no se puede situar cerca de la obra; un pozo sin trayectoria se lista pero no se
  dibuja en 3D.

## Cobertura

Innovación TI6 de Terra — RockFace Terra 1.23.0.
