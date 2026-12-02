# RockFace Tempo: cinética por pirólisis

## Para qué sirve

La generación de petróleo en un modelo de cuenca depende de la cinética de la roca generadora: la rapidez con que su
querógeno se descompone a cada temperatura. La biblioteca de RockFace Tempo tiene cinéticas publicadas para los tipos
de querógeno usuales, pero una roca generadora se describe mejor con la suya. La pestaña **Cinética por pirólisis** la
ajusta a pirólisis de laboratorio de la muestra a varias tasas de calentamiento:

* **La recta de Kissinger** — el desplazamiento de la temperatura de la tasa máxima de generación con la tasa de
  calentamiento da una energía de activación central y un primer factor de frecuencia (Kissinger 1957).
* **Dos modelos** — reacciones paralelas de primer orden con un factor de frecuencia A y una distribución **discreta**
  de energías de activación (una cada 1 kcal/mol) o **gaussiana** (una media y una desviación estándar), los dos
  modelos de Burnham & Braun (1999), ajustados a todas las curvas a la vez.
* **La cuenca** — los modelos ajustados leídos a una tasa de calentamiento geológica (2 °C/Ma por defecto) junto a un
  modelo de la biblioteca: las temperaturas de 10, 50 y 90 % de transformación.
* **Las cinéticas del proyecto** — el ajuste elegido se guarda entre las cinéticas del proyecto, donde la pestaña
  **Generación** y los modelos 2D y 3D lo ofrecen como los de la biblioteca.

## Antes de empezar

* **Pirólisis programadas de una muestra** a tres o más tasas de calentamiento constantes, en un factor de diez o más
  (por ejemplo 1, 3, 10 y 30 K/min), cada una una curva de la tasa de generación (la señal S2) frente a la
  **temperatura de la muestra**, completa desde antes del inicio hasta después del fin del pico.
* Un **archivo CSV** con una fila por punto y tres columnas: `heating_rate_k_min`, `temperature_c` y `signal` (coma,
  punto y coma o tabulación; se entienden otros nombres usuales como "Heating rate (K/min)", "Temperature (°C)" y "S2";
  las líneas que empiezan con # son notas).
* ¿Aún sin datos? **Conjunto ILUSTRATIVO** en esta pestaña: cuatro curvas a 1, 3, 10 y 30 K/min calculadas con la
  cinética genérica de tipo II de la biblioteca (Burnham), con una línea base inclinada y un ruido de 1 % del pico. El
  ajuste debe devolver ese modelo.

## Paso a paso

1. Pestaña **Cinética por pirólisis**, **Importar CSV…** (o **Conjunto ILUSTRATIVO**). El conjunto queda en el proyecto
   y se elige en **Conjunto de pirólisis**; se ajusta en cuanto se elige.
2. La tabla **Corridas** lista cada tasa de calentamiento con sus puntos, su rango de temperatura, su Tmax medido (la
   temperatura de la tasa máxima) y el Tmax y el desajuste de cada ajuste.
3. **Ajuste**: el **Paso de energía** de la distribución discreta (1 kcal/mol por defecto); el **Factor de frecuencia
   A** — vacío para el A de menor desajuste, o un valor a imponer; una **Corrección de temperatura** sumada a todas las
   temperaturas (la diferencia entre el horno y la muestra, si el laboratorio la dio); la **Tasa de calentamiento
   geológica**; el modelo de la biblioteca con que **Comparar con**. **Ajustar**.
4. El texto da la energía y el A de Kissinger, el A, la energía media y la dispersión de cada ajuste, su desajuste
   (raíz de la media de los cuadrados de las diferencias, en % del pico medio) y el R², las temperaturas de 10, 50 y
   90 % de transformación a la tasa geológica, la diferencia entre los dos ajustes allí, el ajuste de menor desajuste y
   los avisos.
5. Los gráficos: **Curvas de pirólisis y ajuste** (elija la distribución al lado), **Energías de activación**,
   **Gráfico de Kissinger** y **A la tasa de calentamiento geológica**. **Guardar el gráfico…** los escribe en PDF, SVG, DXF
   o PNG.
6. **Guardar como cinética del proyecto**: un **Nombre**, la **Distribución** (se propone la de menor desajuste) y la
   **Fase** de lo que genera (petróleo, o gas para una roca propensa a gas). **Guardar cinética**. La fuente de la nueva
   cinética dice qué conjunto, tasas y método la dieron (ILUSTRATIVA cuando el conjunto lo es). **CSV de curvas…**
   escribe las curvas medidas y ajustadas.

## Cómo funciona

* **Las curvas.** A cada curva se le resta la recta entre las medias de sus tres primeros y tres últimos puntos, los
  valores negativos se ponen a cero, y la curva se divide por su área: se vuelve dα/dT, la fracción del potencial
  convertida por grado. Las curvas se comparan cada 2 °C. El Tmax es la cima de una parábola ajustada a los puntos por
  encima del 80 % del pico.
* **Las reacciones.** Cada energía E es una reacción de primer orden k = A·e^(−E/RT). Calentada a la tasa β desde
  100 °C, su fracción convertida es α = 1 − e^(−I), donde I es la suma de k·ΔT/β en pasos de 0,5 °C (trapecios), y su
  tasa es dα/dT = (k/β)·e^(−I). La tasa de un modelo es la suma ponderada de las de sus reacciones.
* **Kissinger.** En la tasa máxima de una reacción de primer orden ln(β/Tm²) = ln(AR/E) − E/(R·Tm) (β en K/s, Tm en K):
  la pendiente de la recta por las corridas da E, su intercepto A. Para una distribución de energías es una energía
  central y un valor inicial de A, no el modelo.
* **Distribución discreta.** Para un A dado las energías son aquellas cuyas reacciones tienen el pico dentro de las
  curvas (dos pasos más a cada lado), y sus pesos se hallan por mínimos cuadrados no negativos en todas las curvas a la
  vez (Lawson & Hanson 1974). Los pesos menores de 0,5 % se toman como ruido, se retiran, y los otros se ajustan de
  nuevo. El A es el de menor desajuste: log A cada 0,25 dentro de ±3 del de Kissinger, luego refinado.
* **Distribución gaussiana.** A, la media y la desviación estándar ajustados por mínimos cuadrados no lineales a partir
  del ajuste discreto; la distribución se corta cada σ/8 en ±3,5σ. Se guarda en el proyecto como una media y una
  desviación estándar.
* **La cuenca.** Cada modelo se calienta a la tasa geológica desde 0 °C con la integración de la biblioteca de
  cinéticas, y se leen las temperaturas de 10, 50 y 90 % de transformación (Ungerer & Pelet 1987). El laboratorio
  calienta unos diez órdenes de magnitud más rápido, así que pequeñas diferencias de A y E en el laboratorio se vuelven
  grandes en la cuenca.
* **Avisos.** Menos de tres tasas de calentamiento; tasas en un factor menor que diez; una curva con más del 5 % de su
  pico en un extremo (cortada, o línea base equivocada); puntos de Kissinger fuera de una recta (r² menor que 0,99); un
  desajuste mayor que 5 %; los dos ajustes a más de 5 °C uno del otro al 50 % en la cuenca.

## Qué se verificó

* **La integración** concuerda con la de la biblioteca (usada por los modelos de cuenca) dentro de 0,0001 de conversión
  de 100 a 600 °C a 10 K/min, y la tasa se integra en la conversión.
* **Una reacción única** (A = 10¹⁴ s⁻¹, 52 kcal/mol) a 2, 5, 15 y 50 K/min: Kissinger da 52,01 kcal/mol y
  log A = 14,02; el ajuste discreto log A = 14,00 y 52,01 kcal/mol con dispersión de 0,07; el gaussiano un σ de 0,05.
* **El conjunto ILUSTRATIVO sin ruido** devuelve la cinética genérica de tipo II: A = 3,004·10¹³ s⁻¹ (3·10¹³), pesos
  0,05, 0,15, 0,45, 0,20, 0,10 y 0,05 a 49–54 kcal/mol, desajuste 0,005 %; 50 % de transformación a 2 °C/Ma a
  131,6 °C, como el modelo.
* **Con 1 % de ruido**: Kissinger 50,7 kcal/mol y 2,4·10¹³ s⁻¹; discreta A = 3,1·10¹³ s⁻¹, 51,4 ± 1,1 kcal/mol,
  desajuste 1,0 %; gaussiana A = 3,5·10¹³ s⁻¹, 51,5 ± 1,1 kcal/mol, desajuste 1,3 %; el Tmax de cada corrida dentro de
  0,6 °C; a 2 °C/Ma 117 / 132 / 147 °C (discreta) y 117 / 132 / 147 °C (el modelo), los dos ajustes a 0,5 °C uno del
  otro al 50 %.
* **Por qué varias tasas**: la curva de 10 K/min sola se ajusta casi igual de bien (desajuste 0,8–1,2 %) con A = 10¹¹,
  10¹³ o 10¹⁶ s⁻¹, que ponen el 50 % de transformación a 103, 126 y 156 °C en la cuenca. Solo con las corridas de 3 y
  10 K/min el ajuste discreto queda 1 °C y el gaussiano 3 °C fuera al 50 %, y se dan los dos avisos.

## Desde un script

```python
import rockface.api as rf
prj = rf.create("kinetics.rockface")
prj.example_pyrolysis()                                    # ILUSTRATIVO
s = prj.read_pyrolysis("my_sample.csv", sample="Shale A")  # o: sus corridas
r = prj.fit_pyrolysis(s["name"], reference="llnl_type2")   # A=…, step=1.0, t_offset=0.0, geo_rate=2.0
print(r.kissinger["E"], r.kissinger["A"])
for name, f in r.fits.items():
    print(name, f.A, f.mean_e, f.sd_e, f.rms_pct)
print(r.geo["models"], r.issues, r.run_rows())
prj.save_pyrolysis_kinetics(r, "Shale A", method="discrete", phase="oil")
prj.pyrolysis_plot(r, "curves.pdf", "py_curves", method="gaussian")
prj.write_pyrolysis_fit_csv(r, "fit.csv")

print(rf.tempo.pyrolysis.extrapolate({"a": prj.kinetics_model("Shale A")}, rate_c_per_ma=5.0)["models"])
```

## Límites y problemas comunes

* **La temperatura de la muestra.** El ajuste usa las temperaturas dadas. El horno de un instrumento puede diferir de
  la muestra en varios grados, y de modo distinto a cada tasa de calentamiento; una **Corrección de temperatura**
  constante solo ayuda cuando la diferencia es la misma en todas las corridas. Puntos de Kissinger fuera de una recta
  son la señal habitual.
* **Un factor de frecuencia.** Los dos modelos comparten un A para todas las energías, como en la biblioteca. Los
  modelos con A que varía con E (ln A = a + b·E) y los modelos de varios componentes (petróleo y gas, o con el
  craqueo del petróleo) se ingresan a mano en el editor de cinéticas de la pestaña Generación.
* **Generación global.** El ajuste describe la generación total de la señal S2, guardada como un componente de la fase
  elegida; la partición entre petróleo y gas necesita otros experimentos (pirólisis en sistema cerrado).
* **La distribución discreta** sigue los datos de cerca y puede mostrar pesos aislados; la gaussiana es más suave.
  Cuando difieren mucho en la cuenca, los datos no fijan la cinética: añada tasas de calentamiento.
* **Matriz mineral y sistemas cerrados.** Las pirólisis en sistema abierto de roca total se ajustan tal como son; los
  efectos de la matriz, de la retención o de la presión no se modelan.

## Cobertura

COVERAGE TMI3 (cinética por pirólisis: energías de activación ajustadas a pirólisis de laboratorio a varias tasas de
calentamiento) — la tercera de las innovaciones de RockFace Tempo, 2.14.0.
