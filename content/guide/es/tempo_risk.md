# RockFace Tempo: incertidumbre, riesgo, calibración bayesiana y escenarios

## Para qué sirve

Un modelo de cuenca se construye con números que nadie conoce con exactitud: el flujo de calor del pasado, el espesor
erosionado en una discordancia, la cinética de la roca madre. Una ejecución da una respuesta; la pestaña
**Incertidumbre y riesgo** da el rango de respuestas que esas dudas permiten, y la probabilidad de cada una:

* **Parámetros con distribuciones** — el flujo de calor, el factor de estiramiento de un rift, la temperatura del
  fondo marino, un espesor erosionado, el espesor o la litología de una capa, el COT, el IH y la cinética de una roca
  madre, la permeabilidad — cada uno con una distribución de sus valores posibles.
* **Ejecuciones de Monte Carlo e hipercubo latino** — el modelo ejecutado una y otra vez con valores sorteados de las
  distribuciones; la estadística de cada resultado (P10, P50, P90), lo que lo controla (sensibilidad y tornado), la
  probabilidad de superar un umbral y, en secciones y modelos 3D, **mapas de riesgo**.
* **Riesgo de fluido** — la probabilidad de que el petróleo sea gas, petróleo, o de que no haya carga.
* **Calibración bayesiana** — los valores de los parámetros que concuerdan con las temperaturas, reflectancias,
  presiones y porosidades medidas, con su incertidumbre, mediante una cadena de Markov.
* **Escenarios** — alternativas con nombre sobre el mismo modelo (otro flujo de calor, columnas acopladas o una a una,
  otro método de migración, otro modelo de reflectancia) ejecutadas y comparadas con el modelo tal como está.

## Antes de empezar

* Un **modelo 1D**, una **sección** o un **modelo 3D** que se ejecute (*RockFace Tempo: la historia de soterramiento* y
  las páginas siguientes); **Cuenca ILUSTRATIVA**, en la barra, graba modelos inventados con datos de calibración.
* Para los parámetros de la roca madre y los resultados de la generación: una roca madre con COT, IH y cinética
  (*generación y expulsión*). Para la calibración: datos medidos en el modelo (*temperatura y madurez*).
* Cada ejecución es una ejecución completa del modelo: un modelo 1D tarda cerca de un segundo, una sección o un modelo
  3D mucho más (use **Columnas: cada columna por separado** para muestrearlos más rápido).

## Paso a paso

1. Pestaña **Incertidumbre y riesgo**, **Modelo**: el modelo a estudiar.
2. **Parámetros**: **Sugerir parámetros y resultados** llena la tabla con un conjunto inicial; cámbielo o añada filas
   con **+**: el parámetro (por ejemplo `heat_flow`, `erosion:Top Oligocene`, `kinetics:Base Salt`), la distribución
   y sus números — las columnas son, según la distribución, *mínimo, moda, máximo* (triangular), *mínimo, máximo*
   (uniforme), *media, desviación estándar* y límites *mínimo, máximo* opcionales (normal), *P10, P90* (log-normal),
   *valor* (fijo); para una litología o valores con pesos, la última columna como `shale:2; sandstone:1`.
3. **Resultados**: marque lo que seguir — la temperatura o la reflectancia actuales en un horizonte, la temperatura
   máxima, el soterramiento máximo, la sobrepresión; la tasa de transformación de una roca madre, el petróleo y el gas
   expulsados, el inicio y el pico de la expulsión; el fluido en el tope de un reservorio (`gas:`, con API y RGP); el
   desajuste de la calibración.
4. **Ejecuciones**: el número de ejecuciones, **Hipercubo latino** o **Monte Carlo**, la semilla (la misma semilla da
   las mismas ejecuciones), para secciones y modelos 3D las columnas y **Ejecutar la migración en cada ejecución**, los
   procesos; **Ejecutar la incertidumbre**. El resumen lista P10, P50 y P90 de cada resultado junto a la ejecución
   base; el panel dibuja la distribución de un resultado, la sensibilidad, las bandas de temperatura y reflectancia, la
   transformación en el tiempo, el mapa de riesgo (con su **umbral**) y el riesgo de fluido.
5. **Tornado (un parámetro por vez)**: cada parámetro en su P10 y su P90, los demás con los valores del propio modelo.
6. **Calibración**: los pasos de la cadena y los de su calentamiento; **Calibrar (bayesiano)** la ejecuta sobre los
   parámetros numéricos de flujo de calor, β, temperatura de la interfaz, erosiones, espesores y permeabilidad. El
   panel dibuja la distribución a priori y a posteriori de cada parámetro y la cadena; **Adoptar la mejor muestra** o
   **Adoptar las medianas a posteriori** escriben esos valores en el modelo.
7. **Escenarios**: **+** añade uno — su nombre, el acoplamiento de las columnas, el método de migración, el modelo de
   reflectancia y sus valores (`heat_flow=1.15; erosion:Top Oligocene=500`); **Ejecutar y comparar los escenarios**.
8. **Guardar los ajustes** guarda todo en el modelo; **Exportar la tabla (CSV)** escribe las ejecuciones, las
   variaciones, la cadena o la comparación.

## Cómo funciona

* **Parámetros.** Cada ejecución cambia una copia del modelo, nunca el modelo: `heat_flow` multiplica el flujo de calor
  sea cual sea su modo; `beta` fija el factor de estiramiento del rift (a lo largo de una sección o en un mapa los
  valores laterales se escalan por la misma razón); `swit` desplaza la temperatura de la interfaz en todas las edades;
  `erosion` fija el espesor removido (perfiles y mapas escalados por la misma razón); `kinetics` desplaza todas las
  energías de activación de la roca madre — un error de 1 kcal/mol en las energías es del orden del que llevan las
  cinéticas medidas (Peters et al. 2018); `perm` multiplica todas las permeabilidades.
* **Distribuciones.** Triangular, uniforme, normal (truncada cuando hay límites), log-normal por su P10 y P90 (el
  logaritmo normal con media (ln P10 + ln P90)/2 y desviación estándar (ln P90 − ln P10)/2,563), fija, valores con
  pesos.
* **Muestreo.** El Monte Carlo sortea cada valor al azar. El **hipercubo latino** corta la probabilidad de cada
  parámetro en tantos estratos iguales como ejecuciones y toma un valor en cada uno, combinando los estratos al azar
  (McKay, Beckman & Conover 1979): la misma dispersión con menos ejecuciones.
* **Estadística.** P10 es el valor por debajo del cual queda el 10 % de las ejecuciones, P90 aquel por debajo del cual
  queda el 90 % (la convención del resto de RockFace); la probabilidad de superar un umbral es la fracción de las
  ejecuciones por encima de él, y en un mapa se calcula en cada nodo.
* **Sensibilidad.** La correlación de rangos de Spearman entre cada parámetro y el resultado en las ejecuciones
  (Saltelli et al. 2008; Helton & Davis 2003): cerca de ±1 el resultado sigue al parámetro; con n ejecuciones, un
  valor por debajo de cerca de 2/√n es ruido. El tornado mueve un parámetro por vez.
* **Fluido.** En un modelo 1D el petróleo y el gas expulsados de cada ejecución, divididos en componentes como en los
  ajustes de la migración, pasan por un flash en el tope del reservorio hoy: gas cuando el vapor ocupa más volumen que
  el líquido. En secciones y modelos 3D, las acumulaciones de la migración de cada ejecución dan lo mismo.
* **Calibración bayesiana.** La cadena se mueve en el espacio de las probabilidades acumuladas de los parámetros, donde
  la distribución a priori es uniforme, de modo que la a posteriori es la a priori por la verosimilitud exp(−½ Σ r²)
  — r los residuos de los datos de calibración divididos por sus incertidumbres, las reflectancias en logaritmo.
  Metropolis de paseo aleatorio (Metropolis et al. 1953; Hastings 1970), reflejado en los límites; el paso se adapta
  durante el calentamiento hacia una aceptación cercana a 0,3 (Roberts, Gelman & Gilks 1997). La manera de cuantificar
  la incertidumbre de un modelo de cuenca sigue a Hantschel & Kauerauf (2009), cap. 7.
* **Escenarios.** La base y cada escenario se ejecutan con los mismos resultados: los valores escritos en una copia, el
  acoplamiento (`1d` multi-1D, `2d`/`3d` acoplado), el método de migración y el modelo de reflectancia elegidos por
  escenario.

## Qué se verificó

* **Distribuciones**: la triangular, la normal truncada y la log-normal dan los percentiles de SciPy; el P10 y el P90
  de la log-normal son los números dados y su mediana la media geométrica de ellos; valores con pesos 3:1 se eligen en
  esa proporción. El hipercubo latino pone exactamente una de 25 ejecuciones en cada uno de los 25 estratos de cada
  parámetro, y la misma semilla da las mismas ejecuciones.
* **El muestreador**: sobre un objetivo gaussiano conocido en dos dimensiones (medias 0,3 y 0,6, desviaciones 0,05 y
  0,1), la cadena de 6000 pasos recupera las medias dentro de 0,015 y las desviaciones dentro del 12 %, con una
  aceptación entre 0,2 y 0,5.
* **Ejecuciones**: con el flujo de calor de 0,8 a 1,2 veces el del modelo, la temperatura de la roca madre crece con
  él en todas las ejecuciones (ρ de Spearman = 1) y su COT no la mueve; P10, P50 y P90 son los percentiles de las
  ejecuciones.
* **Cuenca ILUSTRATIVA, 40 ejecuciones de hipercubo latino de los parámetros sugeridos** (dos procesos, 29 s): la tasa
  de transformación de la roca madre hoy P10 27,7 %, P50 39,9 %, P90 55,0 % (la ejecución base 40,5 %); su
  reflectancia P10–P90 0,51–0,61 %Ro, con probabilidad de 0,18 de superar 0,6 %Ro; petróleo expulsado P10–P90
  7,1–20,2 t/m². La cinética (ρ −0,64) y el flujo de calor (ρ +0,39) controlan la transformación; el tornado concuerda
  (25,4 a 56,6 % para la cinética de +1,3 a −1,3 kcal/mol, 27,3 a 53,3 % para el flujo de calor) y muestra que COT, IH
  y permeabilidad no la mueven. Todas las ejecuciones expulsan petróleo en el reservorio (probabilidad de gas 0).
* **Calibración bayesiana**: los datos ILUSTRATIVOS se hicieron con el propio flujo de calor del modelo; con una a
  priori de 0,6 a 1,4 veces ese valor, 70 pasos dan una a posteriori P10–P90 de 1,01–1,05 (P50 1,02) y bajan el
  desajuste de 0,34 a 0,27. Adoptar valores los escribe en el modelo (β y el espesor erosionado leídos de vuelta).
* **Escenarios**: un escenario más caliente es más caliente y uno más frío es más frío que la base; un escenario sin
  cambios da los números de la base.
* **Una sección con migración** (multi-1D, dos ejecuciones): el mapa de reflectancia de cada ejecución, la
  probabilidad de superar 0,6 %Ro igual a la fracción de las ejecuciones en cada columna, las acumulaciones de cada
  ejecución y su fluido.

## Desde un script

```python
m = prj.tempo_example()                                    # ILUSTRATIVO
m.suggest_risk(save=True)
r = m.uncertainty(n=40, method="lhs", seed=1)
for row in r.table():
    print(row["output"], row["p10"], row["p50"], row["p90"])
print(r.sensitivity("tr:Base Salt")[:3], r.exceedance("ro:Base Salt", 0.6), r.fluid())
t = m.tornado(outputs=["tr:Base Salt"])
c = m.calibrate_bayes(parameters=[{"key": "heat_flow", "dist": "uniform", "lo": 0.6, "hi": 1.4}], steps=300)
print(c.table(), c.misfit())
m.set_risk(scenarios=[{"name": "Caliente", "values": {"heat_flow": 1.15}}])
print(m.scenarios().table())
m.risk_plot(r, "bandas.pdf", "risk_profiles")
```

## Límites y problemas comunes

* Cada ejecución es una ejecución completa del modelo: cientos de ejecuciones de un modelo 3D acoplado tardan horas;
  muestree secciones y modelos 3D columna por columna y deje la ejecución acoplada para la base.
* Los parámetros son independientes: las correlaciones entre ellos (por ejemplo un pasado más caliente y menos erosión)
  no se muestrean.
* La calibración trabaja en modelos 1D y en los parámetros que cambian el soterramiento, la temperatura y la presión; la
  cadena es corta por defecto — mire la traza antes de confiar en una a posteriori.
* La composición del petróleo expulsado viene de la división del petróleo y el gas de las cinéticas, la misma en todas
  las ejecuciones: el riesgo de fluido sigue las cantidades de petróleo y gas, y la gravedad API casi no cambia.
* Con pocas ejecuciones los percentiles y las correlaciones de rangos son gruesos; una correlación de rangos por debajo
  de cerca de 2/√n es ruido.

## Cobertura

COVERAGE PMI1 (distribuciones sobre los parámetros), PMI2 (estadística y riesgo de los resultados, mapas de riesgo,
calibración bayesiana), PMI3 (riesgo de fluido) y PMI4 (varios métodos de simulación y escenarios sobre el mismo
modelo) — RockFace Tempo 2.11.0.
