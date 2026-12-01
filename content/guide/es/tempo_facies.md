# RockFace Tempo: facies a partir de registros y de la sísmica

## Para qué sirve

Una capa de un modelo de cuenca tiene una sola litología hasta que usted diga otra cosa. Dos tipos de dato lo dicen
mejor: el **registro de rayos gamma** de un pozo, que separa arcilla de roca limpia metro a metro, y un **mapa de
impedancia sísmica**, que muestra dónde una capa cambia lateralmente. La pestaña **Módulos especiales**, **Facies**,
los convierte en litologías:

* **Litofacies a partir de un registro** (modelo 1D): el volumen de arcilla de cada muestra, su clase (arenisca,
  arenisca arcillosa, lutita) y, para cada capa clástica, una litología propia — una **litología de lutita** con su
  propia fracción de arcilla, o una mezcla de arenisca y lutita en las proporciones de su volumen de arcilla —
  guardadas en el proyecto y dadas a las capas.
* **Facies a partir de la sísmica** (sección o modelo 3D): en cada columna la litología candidata cuya impedancia a esa
  profundidad es la más cercana a la del mapa, grabada como regiones de facies de la capa (sección) o como mapa de
  facies con su leyenda (modelo 3D).

## Antes de empezar

* Para registros: un **modelo 1D en el pozo** y el registro de rayos gamma en un CSV de dos columnas, TVDSS (m) y GR
  (API), una muestra por línea (una línea de encabezado se salta).
* Para la sísmica: una **sección** o un **modelo 3D** y un **mapa de impedancia** de la capa en el proyecto (una malla
  de una inversión sísmica, importada en *RockFace Tempo: el modelo de la tierra, los pozos y la estratigrafía*); si no
  está en kg/m²/s, el factor que lo convierte.

## Paso a paso

1. Pestaña **Módulos especiales**, **Modelo**, luego **Facies**.
2. **Abrir un registro de rayos gamma…**, el método del **volumen de arcilla** (*lineal*, *Larionov, rocas
   terciarias*, *Larionov, rocas más antiguas*, *Clavier*), las líneas **limpia** y **de arcilla** (0: los percentiles
   5 y 95 del registro) y si las litologías van **al modelo**. **Litofacies del registro** dibuja el volumen de arcilla
   coloreado por clase junto a las capas y lista el volumen de arcilla medio y la litología de cada capa.
3. Para la sísmica: la **capa**, el **mapa de impedancia**, su **factor**, y marque las **litologías candidatas**
   (arenisca y lutita por defecto); **Facies del mapa de impedancia** lista cuántas columnas fueron a cada una; con
   *dar las litologías al modelo* marcado pasan a ser las facies de la capa.

## Cómo funciona

* **Volumen de arcilla.** El índice de rayos gamma I = (GR − GRlimpio)/(GRarcilla − GRlimpio); Vsh = I (*lineal*),
  0,083·(2^(3,7·I) − 1) para rocas terciarias y 0,33·(2^(2·I) − 1) para rocas más antiguas (Larionov 1969, como en
  Asquith & Krygowski 2004), o 1,7 − √(3,38 − (I + 0,7)²) (Clavier, Hoyle & Meunier 1971).
* **Clases**: arenisca por debajo de un volumen de arcilla de 0,35, arenisca arcillosa hasta 0,65, lutita por encima
  (los cortes de RockFace).
* **Litologías de las capas.** Solo cambian las capas clásticas — los rayos gamma separan arcilla de roca limpia, no
  una arenisca de un carbonato o de una sal, así que la creta y la halita conservan las suyas. Una capa cuyo volumen de
  arcilla medio supera 0,65 pasa a ser una **litología de lutita**: la lutita de la biblioteca con una fracción de
  arcilla igual a su Vsh — la fracción de arcilla que fija la permeabilidad de las fangolitas (Yang & Aplin 2010) y el
  shale gouge de las fallas; las demás pasan a ser una mezcla de arenisca y lutita en las proporciones del Vsh. Tomar
  un volumen de lutita por una fracción en masa de arcilla es una suposición que hay que comprobar con núcleo.
* **Facies a partir de la sísmica.** Para cada litología candidata el programa calcula la impedancia acústica que
  tendría en cada columna: su porosidad a la profundidad de la capa bajo el fondo marino (su ley de compactación), luego
  la física de rocas de la geomecánica (la porosidad crítica de Nur y la roca saturada de agua de Gassmann). La
  candidata más cercana a la impedancia del mapa, en el logaritmo, da la litología de la columna — la clasificación de
  facies sísmicas por la física de rocas (Avseth, Mukerji & Mavko 2005). A lo largo de una sección, los tramos de una
  misma litología pasan a ser regiones divididas a medio camino entre columnas; en un modelo 3D los códigos pasan a ser
  una malla del proyecto y su leyenda.

## Qué se verificó

* **Volumen de arcilla**: con índice 0,5 la ley lineal da 0,5, la de Larionov 0,216 (terciarias) y 0,33 (más
  antiguas), y la de Clavier 0,307 — sus fórmulas publicadas.
* **Litofacies de un registro** del pozo ILLUSTRATIVE (lutita 125 API, arenisca arcillosa 75, arenisca 25, creta 15,
  halita 10): la roca madre pasa a ser una litología de lutita con fracción de arcilla igual a su volumen de arcilla,
  la arenisca reservorio queda con volumen de arcilla bajo 0,1, la arenisca arcillosa del medio pasa a ser una mezcla,
  la creta y la halita conservan sus litologías.
* **Facies a partir de la sísmica**: un mapa de impedancia hecho de una división conocida de la capa Top Miocene de la
  sección ILLUSTRATIVE, unos 750 m bajo el fondo marino (arenisca al oeste, lutita al este, 2 % de ruido), se recupera
  en el 95 % de las columnas o más, y las regiones grabadas en la sección dan lutita en el extremo este; una sola
  candidata se rechaza. En la Base Tertiary, unos 1,9 km abajo, arenisca y lutita tienen casi la misma impedancia en
  esta física de rocas (dentro de 2 %, el cruce de arenas y lutitas con la profundidad): allí la impedancia no las
  separa.

## Desde un script

```python
import numpy as np
m = prj.tempo_example()                                    # ILLUSTRATIVE
z = np.arange(1800.0, 6000.0, 1.0)
gr = 70.0 + 50.0 * np.sin(z / 40.0)                          # un registro ILLUSTRATIVE
r = m.lithofacies_from_log(z, gr, method="larionov_tertiary", apply=False)
for row in r["layers"]:
    print(row["layer"], row["vsh"], row["lithology"])
print(prj.vshale([30, 75, 120], 20, 130, "clavier"))
s = prj.tempo_section_example()
out = s.seismic_facies("Top Miocene", "mi mapa de impedancia", ["sandstone", "shale"])   # un mapa suyo
print(out["counts"])
```

## Límites y problemas comunes

* Los rayos gamma ven potasio, torio y uranio, no la arcilla en sí: las areniscas radiactivas (feldespato, mica,
  minerales pesados) y las rocas madre ricas en uranio parecen más arcillosas de lo que son.
* El registro debe estar en TVDSS en el lugar del modelo; un pozo desviado necesita antes sus profundidades
  convertidas.
* La clasificación sísmica solo es tan buena como la inversión y la física de rocas: fluidos distintos del agua,
  cemento y presión no entran en las impedancias de las candidatas. Elija candidatas que de verdad difieran en
  impedancia.
* Una litología por columna y capa: las capas finas por debajo de la resolución sísmica no se ven.

## Cobertura

COVERAGE PMH7 (facies refinadas a partir de la sísmica) y PMH8 (litofacies a partir de datos petrofísicos; litologías
de lutita) — RockFace Tempo 2.10.0.
