# RockFace Tempo: migración, acumulaciones y las fases del petróleo

## Para qué sirve

Una roca generadora que expulsa petróleo y gas es el comienzo de un sistema petrolero, no el final. ¿Adónde fue el
petróleo? ¿Qué estructuras se llenaron, cuáles derramaron, cuáles lo dejaron salir del área? ¿Una trampa tiene
petróleo, gas o petróleo con capa de gas, y qué saldría en superficie — un petróleo de qué gravedad, cuánto gas por
metro cúbico? La pestaña **Migración** responde a estas preguntas en una sección o un modelo 3D, a lo largo del
tiempo, o en un solo mapa de profundidad para una evaluación rápida. Ofrece:

* el **petróleo en componentes**: el petróleo y el gas de las cinéticas divididos del metano al hexano y en grupos más
  pesados, cada uno con sus constantes publicadas, y sus fracciones pesadas caracterizadas por masa molar y gravedad
  específica;
* **cálculos de flash** con una ecuación de estado: las fases (petróleo, gas o ambos) en las condiciones de cada
  trampa y en superficie, con la gravedad API, la relación gas–petróleo (RGP), la relación condensado–gas, las
  densidades, las viscosidades y los factores volumétricos;
* la **envolvente de fases** de cada acumulación, con las condiciones de la trampa sobre ella;
* la **probabilidad de que una trampa tenga gas** y no petróleo, dada la incertidumbre del gas de la carga y de la
  temperatura;
* **caminos de flujo y áreas de drenaje** en el tope de una capa conductora, las **trampas** de su estructura, su
  **llenado y derrame** (el gas se queda, el petróleo se derrama) y las trampas que se unen cuando ambas están llenas;
* **migración a lo largo del tiempo**: en cada paso la estructura de esa edad y la carga expulsada desde el paso
  anterior; las acumulaciones llevadas de un paso al siguiente;
* **migración en un solo mapa**: cualquier mapa de profundidad del proyecto con una carga, para evaluaciones rápidas;
* mapas de las áreas de drenaje y de las acumulaciones, las acumulaciones a lo largo de una sección y una tabla de las
  acumulaciones (CSV).

## Antes de empezar

* Para un modelo: una **sección** o un **modelo 3D** (*RockFace Tempo: el modelo 2D en una sección*, *RockFace Tempo:
  el modelo 3D a partir de mapas*) cuyos ajustes 1D tengan una **roca generadora** (*RockFace Tempo: generación y
  expulsión*), y una **capa conductora**: una capa cuyo tope sigue el petróleo — por defecto la primera capa con el
  papel de reservorio.
* Para un solo mapa: un **mapa de profundidad** del tope de la capa conductora (TVDSS, m) en el proyecto (*RockFace
  Tempo: el modelo de la tierra, los pozos y la estratigrafía*). **Crear el mapa estructural ILLUSTRATIVE** graba uno
  inventado con tres domos.
* La **composición** de lo que generan las cinéticas. La división por defecto — gas: C1 60 %, C2 15 %, C3 12 %, iC4
  3 %, nC4 5 %, nC5 5 %; petróleo: nC6 5 %, C7–C14 45 %, C15+ 50 % (en masa) — es una suposición para empezar, no un
  dato: reemplácela por la composición de los fluidos de su cuenca.

## Paso a paso

1. Pestaña **Migración**: **Modelo o mapa** — una sección, un modelo 3D o *Un solo mapa de profundidad*.
2. Para un modelo: la **capa conductora**, la **relación neto/bruto**, la **saturación de agua irreducible**, la
   **porosidad** (la del propio modelo en el tope de la capa conductora, o **fija**), el **espaciado de los nodos** del
   tope (*la de la superficie*, o una distancia), el número de **pasos de migración** y, en una sección, su **ancho**
   (sus volúmenes son los de una franja de ese ancho).
3. Para un solo mapa: el **mapa de profundidad**, la **carga** (kg/m²) y su **fracción de petróleo**, el **espesor** y
   la **porosidad** de la capa conductora, la **temperatura del fondo marino**, el **gradiente de temperatura** y la
   **lámina de agua**.
4. **Composición del gas y del petróleo generados**: una fila por componente con su parte del gas y del petróleo (% en
   masa). **Sus pseudocomponentes**: un nombre, una masa molar y una gravedad específica; luego aparecen entre los
   componentes.
5. **Petróleo o gas**: la incertidumbre del gas de la carga (σ log-normal), de la temperatura (°C) y el número de
   muestras de la probabilidad de gas.
6. **Guardar y calcular**. Un modelo corre primero su historia 2D o 3D (unos segundos por columna), luego la
   migración. El resumen lista las acumulaciones — posición, fase, columna, petróleo y gas en superficie, gravedad
   API, RGP y probabilidad de gas —, la masa expulsada a la capa conductora, la retenida en trampas y la perdida fuera
   del modelo, y los avisos.
7. En los dos paneles: el **mapa** de las áreas de drenaje (colores pálidos), los caminos de flujo, las acumulaciones
   (petróleo en verde, gas en rojo, numeradas desde la mayor) y los caminos de derrame; la **sección** de la capa
   conductora con sus acumulaciones; o la **envolvente de fases** de una acumulación (elija su número). Mueva el
   control de **edad** por los pasos; **Guardar el gráfico…** graba PDF, DXF, SVG o PNG. **Exportar las acumulaciones
   (CSV)…** graba la tabla.

## Cómo funciona

* **Componentes.** Del metano al n-hexano, la temperatura y la presión críticas, el factor acéntrico y la masa molar
  de la compilación DIPPR (como la tabulan Smith, Van Ness & Abbott) y las gravedades específicas del líquido de la
  tabla de la GPA. Un grupo más pesado se caracteriza por su masa molar M y su gravedad específica γ: su punto de
  ebullición normal por Riazi & Daubert (1980), M = 4,5673·10⁻⁵·Tb^2,1962·γ^−1,0164 (Tb en °R), luego su temperatura y
  presión críticas y su factor acéntrico por Kesler & Lee (1976). El C7–C14 de fábrica es el grupo de número de
  carbono C10 de Katz & Firoozabadi (1978); el C15+ tiene M = 340 y la γ de Søreide (1989).
* **Ecuación de estado.** Peng & Robinson (1976), con el κ(ω) de 1978 para componentes pesados, regla de mezcla de van
  der Waals y coeficientes de interacción binaria (cero si no los da). La estabilidad de una mezcla se prueba con la
  distancia al plano tangente de Michelsen (1982) desde una fase de prueba del lado del vapor y otra del lado del
  líquido, partiendo de los valores K de Wilson; una mezcla inestable se divide por sustitución sucesiva con la
  ecuación de Rachford–Rice. Una fase única es líquida por debajo de la temperatura pseudocrítica de Li (1971) y gas
  por encima. Las densidades llevan la traslación de volumen de Péneloux (1982), ajustada a la gravedad específica de
  cada componente, que no cambia las fases. El agua es una tercera fase que no toma hidrocarburo.
* **En superficie.** Cada fase va al tanque por flash (101,325 kPa, 15,56 °C, una etapa): el volumen del petróleo por
  las gravedades de sus componentes mezcladas idealmente, su gravedad API 141,5/γ − 131,5, el gas como gas ideal; de
  ahí la RGP, la relación condensado–gas y los factores volumétricos. Viscosidades: petróleo por Beggs & Robinson
  (1975), gas por Lee, Gonzalez & Eakin (1966).
* **Probabilidad de gas.** Monte Carlo sobre los componentes livianos de la carga (escalados de forma log-normal) y
  la temperatura (normal): la fracción de flashes en que el gas ocupa más volumen que el petróleo en la trampa.
* **Caminos de flujo.** El tope de la capa conductora es un conjunto de nodos — una malla sobre un modelo 3D (su
  superficie de profundidad atada a los pozos, movida en el tiempo por el soterramiento de las columnas) o puntos a lo
  largo de una sección. Desde cada nodo el petróleo va al vecino de subida más empinada (ocho vecinos, dos en una
  línea): el método del camino de flujo (*ray tracing*; Sylta 1991; Hantschel & Kauerauf 2009). Un nodo más alto que
  todos sus vecinos es la cresta de una trampa; cada nodo pertenece al área de drenaje de la cresta a la que llega su
  camino. Una cresta en el borde del modelo deja salir el petróleo.
* **Carga.** Lo que las rocas generadoras expulsan entre dos pasos de migración llega a la capa conductora en
  vertical, por encima de donde se expulsó, en ese paso. Lo expulsado antes del depósito de la capa conductora se
  cuenta aparte (un aviso).
* **Llenado y derrame.** Una trampa guarda, entre su cresta y su punto de derrame (la salida más somera por el borde
  de su área de drenaje), para cada nodo por encima de la profundidad de derrame la columna (como máximo el espesor de
  la capa conductora) × el área del nodo × porosidad × neto/bruto × (1 − saturación de agua irreducible). Su petróleo
  pasa por flash a la presión y la temperatura de la cresta; más allá de la capacidad el petróleo se derrama primero y
  el gas se queda (Gussow 1954), hacia la trampa más allá del punto de derrame. Dos trampas llenas que derraman una en
  la otra por la misma silla se vuelven una, que se llena más abajo hasta su propio punto de derrame. En cada paso las
  trampas se buscan de nuevo en la estructura de esa edad, y cada acumulación vuelve a su cresta anterior. La masa
  cierra: todo lo cargado está en las acumulaciones o salió del modelo.
* **Un solo mapa.** Lo mismo en un mapa de profundidad con carga uniforme o en mapa, presión hidrostática y
  temperatura lineal.

## Qué se verificó

* **Caracterización**: Kesler & Lee dan al n-heptano 539,9 K, 26,6 bar y ω 0,339 contra 540,2 K, 27,4 bar y 0,350;
  Riazi & Daubert dan su punto de ebullición al 3 %.
* **Ecuación de estado**: la presión de vapor del propano a 300 K sale 0,9988 MPa contra 0,9976 MPa medidos; con la
  traslación de volumen, propano, n-pentano y n-hexano líquidos a 20 °C quedan al 0,4 % de sus densidades (500, 626 y
  659 kg/m³); un flash de metano–butano conserva cada componente e iguala las fugacidades a 10⁻⁸; la solución de la
  cúbica da las raíces de 200 cúbicas aleatorias.
* **El petróleo por defecto** a 30 MPa y 100 °C es un petróleo liviano monofásico de 41 °API y RGP 181 sm³/sm³ cuyo Bo
  (1,55) queda al 6 % de la correlación de Standing; a 15 MPa se divide en petróleo y gas; su envolvente pone la línea
  de burbuja en 22–26 MPa entre 80 y 300 °C. Beggs & Robinson dan 1,79 mPa·s para un petróleo muerto de 35 °API a
  200 °F; Lee, Gonzalez & Eakin dan al metano 0,0116 mPa·s a 300 K.
* **Capacidad**: un domo paraboloide guarda, hasta el medio de sus bordes, π·a·R⁴/2 al 0,01 %.
* **Llenado y derrame**: en la estructura ILLUSTRATIVE los tres domos derraman de este a oeste a 2721,5, 2607,1 y
  2505,1 m, el último fuera del mapa; con poca carga cada uno queda parcialmente lleno, con mucha los tres se llenan
  hasta su punto de derrame y el resto sale; una carga rica en gas da al gas una probabilidad mayor; dos domos llenos
  sobre una misma silla se vuelven una trampa que se llena por debajo de la silla; la masa cierra a 10⁻¹³.
* **A lo largo del tiempo en la sección ILLUSTRATIVE** (capa conductora: la arenisca reservorio, depositada a
  66 Ma): una acumulación en T1, cresta a 3065 m, una columna de 74 m de petróleo de 41 °API con RGP 164 sm³/sm³ y
  probabilidad de gas casi nula; la masa cierra en cada paso.
* **En el modelo 3D ILLUSTRATIVE** la capa conductora buza 20–25 m/km al noreste, más que el flanco del anticlinal
  (unos 16 m/km): no hay cierre en 3D y el petróleo sale del bloque por su esquina suroeste, mientras que a lo largo de
  la línea de la sección el buzamiento es solo de unos 4 m/km y el anticlinal cierra. Un cierre a lo largo de una línea
  no es necesariamente un cierre en 3D.

## Desde un script

```python
s = prj.tempo_section_example()                            # ILLUSTRATIVE
s.set_migration(cell_m=250, steps=10)
for a in s.accumulations():
    print(a["id"], a["phase"], round(a["column_m"]), round(a["api"], 1), round(a["gor"]), a["p_gas"])
s.write_plot("acumulaciones.pdf", kind="migration_section", lang="es")
s.write_plot("envolvente.pdf", kind="pvt_envelope", accumulation=1, lang="es")
mr = prj.migration_single_map(prj.migration_example_map(), charge=500.0, oil_fraction=0.7)
print(mr.mass_balance())
print(prj.pvt_flash({"C1": 0.5, "nC4": 0.5}, 5.0, 60.0))
print(prj.petroleum_properties(1000.0, 200.0, 30.0, 100.0)["api"])
```

## Límites y problemas comunes

* En el método de la trayectoria de flujo el petróleo sube en vertical de la generadora a la capa conductora y se
  mueve en ella al instante; los sellos entre ambas, la percolación invasiva y el flujo de Darcy por las rocas, la
  capacidad del sello, las fallas y la biodegradación están en *RockFace Tempo: migración por las rocas, sellos, fallas
  y biodegradación* (2.9.0).
* Las trampas se buscan en los nodos: un cierre menor que el espaciado de los nodos se pierde; elija un espaciado
  menor.
* Una cresta en el borde del modelo fuga; una estructura que sigue más allá del borde no se ve.
* La composición por defecto es una suposición; los coeficientes de interacción binaria son cero si no se dan; una
  etapa en superficie.
* Las acumulaciones de una sección son las de una franja del ancho de la sección.
* La probabilidad de gas muestrea solo el gas de la carga y la temperatura (la incertidumbre completa llega en la
  2.11.0).

## Cobertura

COVERAGE PMF1, PMF2, PMF3 (componentes, flash, propiedades en superficie, petróleo contra gas), PMG1, PMG2 y PMG9
(migración por camino de flujo con áreas de drenaje, acumulaciones, migración en un solo mapa) — RockFace Tempo 2.8.0.
