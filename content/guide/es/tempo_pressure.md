# RockFace Tempo: presión y compactación

## Para qué sirve

La **historia de presión** sigue la presión de poros de cada capa de un modelo 1D desde su depositación hasta hoy.
Cuando el lodo se sepulta más rápido de lo que su agua puede salir, el agua pasa a soportar parte del peso de las
rocas de encima, la presión sube por encima de la hidrostática (**sobrepresión**) y la roca queda más porosa de lo
que quedaría (**subcompactación**). Es el **desequilibrio de compactación**, la causa más común de sobrepresión en
cuencas jóvenes. La pestaña **Presión** ofrece:

* la **compactación por esfuerzo efectivo**: la porosidad sigue el mayor esfuerzo efectivo que la roca ha
  soportado, no su profundidad;
* la **sobrepresión** en el tiempo, con el agua fluyendo por la **permeabilidad** de cada litología;
* la **cementación de cuarzo** de las areniscas con la temperatura, que reduce su porosidad y permeabilidad;
* un **límite de fractura** por encima del cual la roca se considera fracturada y libera agua;
* las **presiones y porosidades medidas**, el desajuste, la **calibración de la permeabilidad** y la **presión de
  poros prevista a partir de la porosidad**;
* los gráficos: la historia de soterramiento con **líneas de igual sobrepresión**, las presiones y el esfuerzo
  efectivo de hoy en profundidad, la porosidad y la permeabilidad de hoy, y la presión de un horizonte en el tiempo.

## Antes de empezar

* Un modelo 1D con su historia de soterramiento y su historia térmica (*RockFace Tempo: la historia de
  soterramiento*, *RockFace Tempo: temperatura y madurez*) — las temperaturas determinan la viscosidad del agua y la
  cementación. La **cuenca ILLUSTRATIVE** ya tiene pruebas de presión y porosidades de registro ILLUSTRATIVE en
  ILLUSTRATIVE-T1.
* La pestaña **Litologías** muestra la **ley de permeabilidad** de cada litología, su permeabilidad a una porosidad de
  0,2 (en milidarcy) y su fracción de cuarzo detrítico. Sus litologías reciben una ley y sus valores; una litología
  sin ellos se trata como una lodolita con 50 % de arcilla, con un aviso.

## Paso a paso

1. Pestaña **Presión**: elija el **modelo**; su historia de presión se calcula en el acto.
2. **Compactación y sobrepresión**: marque **Cementación de cuarzo** para que las areniscas se cementen por encima de
   la **temperatura de inicio** (80 °C por defecto); fije el **límite de fractura** como una fracción (0,9 por
   defecto) — la presión de poros queda por debajo de la hidrostática más esa fracción de la diferencia entre la
   litostática y la hidrostática.
3. **Factores de permeabilidad**: una fila por litología (o **todas las litologías**) con un factor que multiplica
   su permeabilidad; 1 la deja como está.
4. **Presiones y porosidades medidas**: una fila por medida — el **tipo** (presión de poros en MPa o porosidad como
   fracción), la **TVDSS** en metros, el **valor** y su **incertidumbre** (vacía: 1 MPa o 0,03). **Importar CSV…**
   lee un archivo con las columnas kind, depth_m, value y, opcionalmente, sigma y note. Estas filas viven en la misma
   tabla que las temperaturas y reflectancias de la pestaña térmica; cada pestaña muestra y guarda sus propios tipos.
5. **Guardar y calcular**. El resumen da las presiones en la base hoy, la presión, la sobrepresión y la porosidad en
   cada horizonte y, para cada tipo de medida, el número de puntos, la diferencia media (modelo menos medido) y su
   raíz cuadrática media; un aviso dice cuándo se alcanzó el límite de fractura.
6. **Calibrar la permeabilidad** de una litología o de todas: el factor que hace mínimo el desajuste se encuentra
   (entre 0,001 y 1000) y se guarda; el resumen lo muestra antes y después.
7. **Presión desde las porosidades medidas** convierte cada porosidad medida en una presión de poros por la relación
   de profundidad equivalente de su litología y la compara con el modelo.
8. Elija los **gráficos** en los dos paneles y **Guardar el gráfico…** (PDF, DXF, SVG o PNG). **Exportar las
   presiones (CSV)…** escribe la presión de poros, la sobrepresión y la presión litostática de cada horizonte en
   cada paso de tiempo.

## Cómo funciona

* **Esfuerzos.** La presión hidrostática es la de una columna de agua desde la superficie del mar de la época; la
  litostática suma el peso de los granos de encima menos su empuje, que no depende de la porosidad; el esfuerzo
  efectivo es la litostática menos la presión de poros (Terzaghi). Las presiones son manométricas, en MPa.
* **La tendencia de compactación normal.** La ley porosidad–profundidad de la litología (Athy; Sclater & Christie
  1980) se convierte en una ley porosidad–esfuerzo efectivo: bajo presión hidrostática, una columna de la litología
  tiene en cada profundidad un esfuerzo efectivo conocido, y una roca con ese esfuerzo efectivo recibe esa porosidad
  — la relación de **profundidad equivalente** (Magara 1978). Con presión hidrostática la columna se compacta
  exactamente como en la historia de soterramiento; con sobrepresión se compacta menos. La descarga no hincha la
  roca.
* **La sobrepresión.** En cada celda el agua perdida por la compactación tiene que salir por las celdas de encima
  (ley de Darcy; Gibson 1958; Bethke & Corbet 1988). La ecuación se resuelve implícitamente en cada paso de tiempo,
  con sobrepresión nula en el fondo del mar y sin flujo por la base; la compresibilidad de la roca viene de la
  tendencia, la del agua es 4,5·10⁻¹⁰ 1/Pa (Fine & Millero 1973), y la viscosidad del agua cambia con la temperatura
  de la historia térmica. Los espesores de sólido se ajustan de nuevo para que los espesores de hoy se respeten con
  esa compactación.
* **Leyes de permeabilidad**, cada una con su fuente: **Kozeny–Carman** (Carman 1937), k = 0,2·φ³/((1 − φ)²·Sg²),
  con Sg la superficie de los granos por volumen — a partir del tamaño de grano (arenisca: 0,25 mm, Wentworth 1922)
  o de la superficie específica (creta: 2 m²/g, Røgen & Fabricius 2002); **lodolitas** por Yang & Aplin (2010), a
  partir del índice de vacíos y la fracción arcilla (lutita: 0,6); **constante** (halita 10⁻²² m², Beauheim &
  Roberts 2002; basamento 10⁻²⁰ m², un valor redondo); **mezclas** por la media geométrica de sus componentes a la
  misma porosidad (Warren & Price 1961), como la arenisca arcillosa (mitad arenisca, mitad lutita).
* **Cementación de cuarzo** (Walderhaug 1996): por encima de la temperatura de inicio el cuarzo precipita sobre los
  granos de cuarzo detrítico a una tasa que crece diez veces cada 45 °C, sobre una superficie que se reduce a medida
  que los poros se cierran; la porosidad es la porosidad mecánica menos el cemento, y la permeabilidad la sigue. La
  arenisca de la biblioteca tiene 65 % de granos de cuarzo, la arenisca arcillosa la mitad.
* **Presión a partir de la porosidad.** Una porosidad medida da, por la tendencia de su litología, el esfuerzo
  efectivo que la roca soportó; la presión de poros es la litostática del modelo menos ese esfuerzo. Donde la roca
  está en descarga o cementada esto da presión de menos; la sal y otras rocas sin tendencia no dan ninguna.

## Qué se verificó

* **Consolidación** de una capa cargada, drenada en el tope y cerrada en la base, contra la solución en serie de
  Terzaghi: dentro del 1 % de la carga; una carga sin flujo la soporta entera el agua.
* **El límite hidrostático**: una arenisca permeable depositada despacio mantiene la presión hidrostática, y cada
  celda tiene la porosidad de la historia de soterramiento a su profundidad (dentro de 0,003).
* **El límite no drenado**: un lodo impermeable depositado rápido soporta más del 95 % de la carga en su agua y
  mantiene una porosidad por encima de 0,55; con un límite de fractura de 0,8 la sobrepresión se detiene en 0,8 de la
  carga.
* **Cementación de cuarzo**: la integración paso a paso es igual a la forma cerrada de Walderhaug para un
  calentamiento constante.
* **Viscosidad del agua** dentro del 1,5 % de los valores de referencia a 20 y 100 °C; **Kozeny–Carman** y **Yang &
  Aplin** iguales a sus fórmulas.
* **La cuenca ILLUSTRATIVE**: las areniscas y la creta quedan cerca de la hidrostática; la lutita bajo la sal,
  sellada por ella, llega a unos 30 MPa de sobrepresión y mantiene porosidades cerca de 0,3–0,5. Sus medidas se
  tomaron del modelo con las permeabilidades por defecto y errores de 0,5 MPa y 0,02. Con todas las permeabilidades
  desplazadas diez veces (factor 0,1), la calibración devuelve el factor a cerca de 1,4 y el desajuste cae unas ocho
  veces.
* **Lo que los datos no dicen**: en la cuenca ILLUSTRATIVE la sobrepresión bajo la sal la controla el sello de sal,
  así que la permeabilidad de la lutita sola queda mal resuelta — calibrar solo la lutita deja su factor en casi
  cualquier valor entre 1 y 10 con el mismo desajuste. Un desajuste plano dice que los datos no restringen ese factor.

## Desde un script

```python
m = prj.tempo_example()                       # ILLUSTRATIVE
ph = m.pressure()
print(ph.horizon("Base Salt")["u"][-1])       # sobrepresión hoy, MPa
print(ph.misfit()["by_kind"])                 # n, sesgo y RMS de presiones y porosidades
m.set_pressure(perm_factor={"*": 0.1})
print(m.calibrate_permeability("*"))          # el factor antes y después, los desajustes
print(m.predict_pressure([(5500.0, 0.35)]))   # presión de poros a partir de una porosidad
print(prj.earth().permeability("sandstone", [0.1, 0.2]))      # m²
m.write_plot("presion.pdf", kind="pressure", lang="es")
m.write_plot("sobrepresion.svg", kind="burial_pressure", lang="es")
m.write_pressure_csv("presion.csv")
```

## Límites y problemas comunes

* La historia es la de un punto (1D): el agua fluye solo en vertical; el drenaje lateral a lo largo de una arenisca
  inclinada llega con el modelo 2D (2.6.0).
* Solo se modela el desequilibrio de compactación; la sobrepresión por la expansión del agua con el calor, por la
  generación de hidrocarburos (2.5.0) o por la transformación de las arcillas no.
* La descarga es rígida: la roca no se hincha ni libera agua almacenada.
* Las temperaturas vienen de la historia térmica calculada con la historia de soterramiento hidrostática; el pequeño
  cambio de geometría por la sobrepresión no vuelve a ellas.
* El límite de fractura es una fracción simple de la sobrecarga efectiva, no un modelo de esfuerzos.
* Un punto de calibración por debajo de la celda más profunda o por encima del fondo del mar queda fuera y se cuenta
  en un aviso.

## Cobertura

COVERAGE PMB3 (permeabilidad y compactación por esfuerzo efectivo), PMB6 (porosidad reducida por cementación de
cuarzo), PMC7 (presión de poros por desequilibrio de compactación y su historia), PMD5 (calibración por presión y
porosidad; predicción de la presión de poros) — RockFace Tempo 2.4.0.
