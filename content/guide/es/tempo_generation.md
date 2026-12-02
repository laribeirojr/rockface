# RockFace Tempo: generación y expulsión

## Para qué sirve

Una **roca generadora** contiene materia orgánica (querógeno) que, enterrada y calentada, se transforma en petróleo y
gas. La pestaña **Generación y expulsión** sigue esa transformación en cada roca generadora de un modelo 1D, desde su
depósito hasta hoy, y dice **cuándo** empezó la roca a liberar petróleo, **cuánto** generó y **cuánto salió** de
ella. Ofrece:

* las **rocas generadoras** del modelo con su contenido orgánico (**COT**), su calidad (**índice de hidrógeno, IH**)
  y su **cinética** — la rapidez con que el querógeno reacciona con la temperatura;
* una **biblioteca de cinéticas** con la fuente de cada valor y un **editor** para las suyas;
* la **tasa de transformación** (la parte del querógeno ya convertida) en el tiempo;
* el petróleo y el gas **generados**, **retenidos** en la roca generadora, **expulsados** de ella y, para el petróleo
  que queda, **craqueados** a gas y coque;
* el **inicio de la expulsión** (edad y temperatura), su tasa máxima y su fin, el COT y el IH de hoy;
* el **diagrama de eventos** del sistema petrolero y los gráficos de la generación y de la cinética.

## Antes de empezar

* Un modelo 1D con su historia de soterramiento y su historia térmica (*RockFace Tempo: la historia de
  soterramiento*, *RockFace Tempo: temperatura y madurez*) — las temperaturas gobiernan las reacciones.
* Las capas del modelo tienen sus **papeles** (generadora, reservorio, sello, sobrecarga) en la pestaña **Modelo de
  cuenca**; el diagrama de eventos los dibuja.
* La **cuenca ILLUSTRATIVE** ya tiene una roca generadora ILLUSTRATIVE: la lutita bajo la sal con COT de 4 % e IH de
  500 mg HC/g COT, con la cinética tipo II del LLNL. La riqueza es inventada; la cinética es publicada.

## Paso a paso

1. Pestaña **Generación y expulsión**: elija el **modelo**; su historia se calcula en el acto.
2. **Rocas generadoras**: una fila por roca generadora — la **capa** (por su horizonte de tope), el **COT** en %, el
   **IH** en mg HC/g COT (los valores al depositarse, antes de cualquier conversión) y la **cinética**. **+** añade una
   fila, **−** quita la seleccionada.
3. **Expulsión y craqueo**: el **petróleo retenido** y el **gas retenido** por gramo de carbono orgánico (0,1 y 0,02
   por defecto), el **carbono en el petróleo** (0,85 por defecto) y si el petróleo retenido se **craquea** a gas y
   coque.
4. **Biblioteca de cinéticas**: elija un modelo para ver sus componentes, su craqueo y su fuente. **Editar…** lo abre
   en el editor (un modelo de la biblioteca se guarda como copia con un nombre nuevo), **Nueva…** empieza uno vacío,
   **Eliminar** quita uno suyo que ninguna roca generadora use, **Importar…** y **Exportar…** leen y escriben un modelo
   en JSON.
5. En el **editor**: el **nombre** y la **fuente** (la publicación); una fila por **componente** con su nombre, su
   **fase** (petróleo o gas), su **fracción del potencial**, su factor de frecuencia **A** (1/s), sus **energías**
   (kcal/mol) y sus **pesos**, separados por comas. **Gaussiana (media, σ)** llena la fila seleccionada con una
   distribución normal de energías. Marque **Craqueo del petróleo retenido** para dar su rendimiento en gas (el resto
   es coque), A, energías y pesos. **Guardar** verifica y conserva el modelo.
6. **Guardar y calcular**. El resumen da, para cada roca generadora, el COT y el IH al depositarse y hoy, la tasa de
   transformación de hoy, el petróleo y el gas generados, expulsados y retenidos (kg por m² de la capa), el inicio de
   la expulsión con su edad y temperatura, la edad de la tasa máxima y la edad en que había ocurrido el 99 % de la
   expulsión de hoy; siguen los avisos.
7. Elija los **gráficos** en los dos paneles — **generación y expulsión en el tiempo**, el **diagrama de eventos**, la
   **cinética**, la historia de soterramiento con las ventanas de madurez, la historia de soterramiento — y **Guardar
   el gráfico…** (PDF, DXF, SVG o PNG). **Exportar la generación (CSV)…** escribe la tasa de transformación y las masas
   de cada roca generadora en cada paso de tiempo.

## Cómo funciona

* **Cinética.** El querógeno es un conjunto de **componentes**, cada uno un conjunto de reacciones paralelas de primer
  orden con la tasa k = A·exp(−E/RT) para cada energía de activación E de su distribución (Tissot & Espitalié 1975;
  Burnham & Sweeney 1989). La parte que queda de una reacción es exp(−I), con I la tasa sumada a lo largo de la
  historia de temperatura; la tasa de transformación del componente es la suma ponderada de las partes convertidas.
  Dentro de un paso de tiempo la temperatura cambia linealmente, y el paso se divide en subpasos bastante cortos para
  que la tasa más rápida cambie poco.
* **Potencial.** El petróleo que una celda puede generar es su masa de roca × COT × IH; la fracción de cada componente
  se vuelve petróleo o gas a medida que se convierte. Un modelo de **dos componentes** tiene un componente de petróleo
  y uno de gas; un modelo **global**, un componente tomado como petróleo; un modelo **multicomponente**, los que se
  quiera.
* **Craqueo.** El petróleo retenido en la roca generadora se craquea por sus propias reacciones de primer orden; una
  parte (el rendimiento) se vuelve gas y el resto coque, que queda en la roca como carbono.
* **Retención y expulsión.** La roca generadora retiene petróleo hasta una capacidad proporcional a su carbono orgánico
  residual (Pepper & Corvi 1995, parte III: unos 0,1 g de petróleo y 0,02 g de gas por gramo de carbono); lo que la
  excede se expulsa en ese paso. El carbono residual es el carbono inicial menos el carbono del petróleo generado (su
  fracción de carbono) más el coque; disminuye al madurar la roca, que retiene menos.
* **COT e IH de hoy.** El COT es el carbono residual (con el del petróleo retenido) sobre la masa de roca; el IH es el
  potencial aún no convertido sobre ese carbono.
* **El diagrama de eventos** (Magoon & Dow 1994) muestra cuándo se depositaron las capas de cada papel, el período de
  expulsión de cada roca generadora y el **momento crítico**, tomado aquí como el de la mayor tasa de expulsión.
* **Las cinéticas de la biblioteca**, con sus fuentes: **Tipo II (LLNL), petróleo y gas** — A = 3,012·10¹³ 1/s, 5,
  20, 50, 20 y 5 % del potencial a 49–53 kcal/mol, potenciales de petróleo y gas de 350 y 65 mg/g COT, craqueo del
  petróleo con A = 1,015·10¹² 1/s y 54 kcal/mol, la mitad a gas (Lawrence Livermore National Laboratory, Burnham &
  Sweeney 1989, según la tabla 3 del artículo 98004 de AAPG Search and Discovery); **Tipo II-S, Monterey** y **Tipo
  II-S, Kirkuk** — A = 1,5·10¹⁴ 1/s con distribuciones discretas de 40 a 60 kcal/mol (Tissot, Pelet & Ungerer 1987, en
  la misma tabla); **Tipo I, genérico** y **Tipo II, genérico** (Burnham, Lawrence Livermore National Laboratory, OSTI
  10185623); y las **organofacies de Pepper & Corvi** (1995, parte I, Marine and Petroleum Geology 12(3): 291–319,
  tablas 3, 4 y 6), cada una con un componente de petróleo y uno de gas como una distribución gaussiana de energías
  con un solo A, y la fracción de gas G° típica de la organofacies: **A** (marina, silícea o carbonática; petróleo
  A = 2,13·10¹³ 1/s, media 206,4 kJ/mol, σ 8,2; gas 0,17), **B** (marina, siliciclástica; 8,14·10¹³, 215,2, 8,3; gas
  0,17), **C** (lacustre; 2,44·10¹⁴, 221,4, 3,9; gas 0,13), **D/E** (terrígena, cerosa; 4,97·10¹⁴, 228,2, 7,9; gas
  0,23) y **F** (terrígena, pobre en ceras; 1,23·10¹⁷, 259,1, 6,6; gas 0,44). Los autores consideran poco confiable la
  cinética de gas de D/E, así que D/E usa la cinética de gas de F, como ellos recomiendan. Otros conjuntos publicados
  se ingresan en el editor con su fuente.

## Qué se verificó

* La **conversión isotérmica** es igual a la forma cerrada 1 − exp(−k·t) hasta 10⁻⁹.
* El **calentamiento constante** concuerda con un integrador adaptativo de EDO (LSODA) dentro de 4·10⁻⁶ en la tasa de
  transformación.
* Las **distribuciones gaussianas** conservan su media y su desviación estándar; una dada en kJ/mol se convierte.
* **Balance de masa**: el petróleo generado es igual al retenido, expulsado y craqueado, y el petróleo craqueado es
  igual al gas y al coque que formó, hasta 10⁻⁹ de las cantidades. Sin retención todo se expulsa; con una retención
  muy grande, nada.
* El **craqueo en sistema cerrado** a temperatura constante sigue exp(−k·t), con la mitad del petróleo craqueado a
  gas.
* **Orden de las cinéticas** a una tasa de calentamiento geológica de 2 °C/Ma: los querógenos tipo II-S, ricos en
  azufre, convierten primero (la mitad hacia 110 °C), el tipo II cerca de 130 °C y el tipo I al final (hacia 142 °C),
  como describe la literatura.
* **Las organofacies de Pepper & Corvi** contra las ventanas de su tabla 5 (de 10 a 90 % convertido a 2 °C/Ma):
  petróleo A 95–135 °C, B 105–145, C 120–140, D/E 120–160, F 145–175; gas A 105–155, B 140–210, C 135–170, D/E y F
  175–220. Todos los límites se cumplen a menos de 5 °C, salvo el final del gas de C (178 °C contra 170).
* **La cuenca ILLUSTRATIVE**: su roca generadora, depositada sobre un rift caliente, empieza a expulsar a 122 Ma cerca
  de 86 °C, tiene su mayor tasa de expulsión a 120 Ma y está convertida en un 40 % hoy, con un 72 % de su petróleo
  expulsado; su COT baja de 4 a 3,5 % y su IH de 500 a unos 340.

## Desde un script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
gh = m.generation()
s = gh.source("Base Salt")
print(s.tr[-1], s.onset, s.peak, s.toc_now, s.hi_now)
print({k: v[-1] for k, v in s.masses.items()})             # kg/m² hoy
print(prj.kinetics())                                      # la biblioteca con sus fuentes
print(prj.kinetics_model("pepper_corvi_b")["components"][0]["A"])   # organofacies B, petróleo
prj.save_kinetics({"name": "ILLUSTRATIVE gaussian", "source": "ILLUSTRATIVE",
                   "components": [{"phase": "oil", "A": 1e14, "mean": 52.0, "sigma": 2.0}]})
m.set_generation(sources={"Base Salt": {"toc": 4.0, "hi": 500.0, "kinetics": "ILLUSTRATIVE gaussian"}},
                 oil_sorption=0.15)
m.write_plot("eventos.pdf", kind="events", lang="es")
m.write_plot("cinetica.svg", kind="kinetics", lang="es")
m.write_generation_csv("generacion.csv")
```

## Límites y problemas comunes

* La historia es la de un punto (1D); adónde va el petróleo expulsado — migración y acumulación — llega en la
  2.8.0–2.9.0, y los modelos 2D y 3D en la 2.6.0 y la 2.7.0.
* La expulsión sigue solo una capacidad de retención; la presión del petróleo generado y su efecto en la presión de
  poros no se modelan.
* El gas generado y expulsado es una sola fase; su composición y la del petróleo (componentes como C1, C2–C5, C6+) no
  se siguen.
* El COT y el IH son los del depósito; los valores medidos en muestras maduras deben restaurarse antes.
* Un modelo cinético vale lo que vale su fuente: un modelo sin craqueo deja el petróleo retenido sin craquear, con un
  aviso.

## Cobertura

COVERAGE PME1 (rocas generadoras: contenido orgánico, calidad y cinética), PME2 (una base de cinéticas de reacción;
cinéticas de dos componentes), PME3 (cinéticas multicomponente), PME4 (tasa de transformación, generación e inicio de
la expulsión), PME5 (adsorción en la roca generadora y expulsión), PME6 (editor de cinéticas y componentes) — RockFace
Tempo 2.5.0; las organofacies de Pepper & Corvi en la 2.14.1.
