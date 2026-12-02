# RockFace Tempo: termocronología

## Para qué sirve

La vitrinita y las temperaturas del pozo dicen cuán calientes están las rocas y lo más calientes que estuvieron. El
apatito dice **cuándo**: sus trazas de fisión se acortan y desaparecen entre unos 60 y 110 °C, y su helio escapa entre
unos 40 y 80 °C. La pestaña **Termocronología** predice, por la propia historia térmica del modelo, lo que el
laboratorio debería haber medido en cada muestra y lo pone junto a lo que midió:

* **Trazas de fisión en apatito** — la edad y las longitudes de las trazas proyectadas en el eje c, por el modelo de
  borrado de Ketcham et al. (2007), con la cinética de los granos dada por el Dpar.
* **(U-Th)/He en apatito** — la edad de cada grano a partir de su radio, U y Th, con la difusión del helio del modelo
  de daño por radiación RDAAM (Flowers et al. 2009) o del apatito de Durango (Farley 2000).
* **Calibración** — las edades y longitudes entran en la tabla de calibración térmica, de modo que el flujo de calor se
  ajusta a ellas (solas o con temperaturas y reflectancias) y la calibración bayesiana las usa.

## Antes de empezar

* Un **modelo 1D en un pozo** que corre (*RockFace Tempo: temperatura y madurez*).
* **Muestras de ese pozo con profundidad** y, en **Análisis** de una descripción (*Análisis y solicitudes de
  análisis*):
  * **Trazas de fisión en apatito** — edad central y su 1σ (Ma), la longitud media proyectada en el eje c (MTL) y su
    desviación estándar, Dpar (µm, HNO₃ 5,5 M), los números de granos y de longitudes, y las propias longitudes en la
    tabla (µm, proyectadas en el eje c);
  * **(U-Th)/He en apatito** — una fila por grano: nombre, edad corregida por eyección α y su 1σ (Ma), U y Th (ppm) o
    eU, el radio de la esfera equivalente (µm) y el Ft (calculado si está vacío).
* ¿Aún sin análisis? **Cuenca ILUSTRATIVA** en la barra de herramientas y luego **Análisis ILUSTRATIVOS** en esta
  pestaña: cinco muestras inventadas del pozo ILLUSTRATIVE-T1, cada una con un análisis AFT (100 longitudes) y tres
  granos de He.

## Paso a paso

1. Pestaña **Termocronología**, **Modelo**: un modelo 1D en un pozo. La tabla lista las muestras por profundidad:
   TVDSS, la edad de la roca en el modelo, la mayor temperatura de su celda, la edad AFT, la MTL y la edad He media
   junto a las del modelo. La tabla de abajo lista los granos de He con eU, radio, Ft, la edad y la edad del modelo.
2. **Cómo el modelo lee los granos**: deje vacía la **Edad de procedencia** si los granos llegaron sin trazas ni helio
   (reiniciados), o indique una edad (Ma) para mantenerlos a la temperatura del depósito desde entonces — un sustituto
   simple de su historia detrítica. **Difusión del helio**: RDAAM o apatito de Durango. **Aplicar**.
3. El texto de abajo da el desajuste por tipo (diferencia media, RMS y χ²) y las verificaciones: una edad más antigua
   que su roca cuando los granos se toman como reiniciados, una edad a más de 2σ del modelo.
4. **Usar en la calibración** escribe las filas (edades AFT, MTL, una fila por grano de He) en la tabla de calibración;
   escritas de nuevo, reemplazan las anteriores y las demás filas se mantienen. **Ajustar el flujo de calor** las
   escribe y ajusta el factor del flujo de calor a toda la tabla (guardado). La tabla también la usan **Temperatura y
   madurez → Calibrar** e **Incertidumbre y riesgo → Calibración**.
5. Los gráficos: **Termocronología según la profundidad**, **Longitudes de trazas de una muestra**, **Una muestra por
   las zonas de borrado** y **Edades He según eU** (elija la muestra al lado). **CSV…** escribe las dos tablas.

## Cómo funciona

* **Borrado.** La longitud reducida r = l/l0 del apatito más resistente tras t segundos a T kelvin sigue el ajuste
  curvilíneo en abanico de Ketcham et al. (2007) a las longitudes proyectadas en el eje c: (1/r − 1)^α = C0 +
  C1·(ln t − C2)/(ln(1/T) − C3), con C0 = 0,39528, C1 = 0,01073, C2 = −65,12969, C3 = −7,91715 y α = 0,04672. El
  apatito de la muestra se borra más rápido: r = ((r_mr − r_mr0)/(1 − r_mr0))^κ, κ = 1,04 − r_mr0, r_mr0 =
  0,84·((4,58 − Dpar)/2,98)^0,21 (0,83 sin Dpar).
* **Una historia.** La historia térmica de la celda de la muestra se corta en pasos de a lo sumo 1 °C. Las trazas
  nacidas en cada paso se borran paso a paso: a cada nueva temperatura se busca el tiempo que daría la longitud actual
  (el tiempo equivalente) y se suma la duración del paso.
* **Edad y longitudes.** La longitud de cada población da una densidad de trazas (1,600·r − 0,600 por encima de
  r = 0,765, 9,205·r² − 9,157·r + 2,269 por debajo; Ketcham et al. 2000); la edad es la suma de densidad × duración
  dividida por 0,893, la densidad del patrón de edad. La distribución de longitudes suma una curva normal por
  población en torno a r·l0 (l0 = 16,10 + 0,205·Dpar µm, Carlson et al. 1999, o 16,62 µm), con dispersión
  σ = 0,00615·l² − 0,177194·l + 1,829975 µm, sin trazas menores que 7,31 µm.
* **Helio.** El helio producido por el U y el Th se difunde fuera de una esfera del radio del grano: 60 capas de igual
  espesor, implícito en el tiempo, la superficie a cero. RDAAM: D/a² = (D0L/a²)·e^(−EL/RT) / ((ψ·e + ω·e³)·
  e^(Etrap/RT) + 1) con ln(D0L/a²) = 9,733 s⁻¹ para 60 µm, EL = 122,3 y Etrap = 34 kJ/mol, ψ = 10⁻¹³ cm²,
  ω = 10⁻²² cm⁶ (conjunto de parámetros 2 de Flowers et al. 2009), e el daño del decaimiento α contado como trazas de
  fisión y borrado como ellas (r_mr0 = 0,83). Apatito de Durango: Ea = 138 kJ/mol, D0 = 10^1,5 cm²/s (Farley 2000).
  La edad del modelo se compara con la edad medida corregida por eyección α; el Ft de una esfera (Farley et al. 1996)
  cuando el laboratorio no lo dio. eU = U + 0,235·Th.
* **Filas de calibración.** Edad AFT con su 1σ (si no, 10 %), MTL con el error estándar de la media (DE/√n, al menos
  0,15 µm; si no, 0,2 µm), cada grano de He con su 1σ (si no, 10 %).

## Qué se verificó

* **La ecuación de borrado frente a un ajuste independiente**: el modelo de 2007 y el ajuste de Ketcham et al. (1999)
  para el apatito resistente B2 dan r = 0,910 y 0,909 tras 1 hora a 300 °C, 0,841 y 0,848 tras 10 Ma a 100 °C, 0,941
  y 0,934 tras 100 Ma a 20 °C; el tiempo equivalente devuelve la longitud de la que vino.
* **Trazas de fisión**: enfriada rápido hace 100 Ma y mantenida a 20 °C, edad 98,2 Ma, MTL 15,35 µm, dispersión
  0,58 µm; tras 90 Ma a 75 °C, 62,3 Ma, 12,91 µm y 1,30 µm; enfriando a 10 °C/Ma el sistema se cierra a 103 °C.
* **Helio**: un grano de 60 µm que se enfría a 10 °C/Ma desde 120 °C se cierra a 70,5 °C con la cinética de Durango
  (70 °C en Farley 2000 y en Flowers et al. 2009); con el RDAAM, 58,5 °C con 28 ppm de eU y 63,1 °C con 150 ppm
  (Flowers et al. informan 62 °C con 28 ppm en su programa: una diferencia de unos 3,5 °C que no hemos resuelto). Tras
  90 Ma a 60 °C, edades RDAAM de 9,0, 27,2 y 81,1 Ma con 5, 28 y 150 ppm de eU (la tendencia del daño por radiación),
  Durango 18,2 Ma cualquiera que sea el eU. Un grano mantenido frío guarda todo su helio (49,9 de 50 Ma); Ft = 0,63
  para una esfera de 40 µm; una edad devuelve exactamente su helio.
* **Análisis ILUSTRATIVOS** (la propia historia del modelo, procedencia a 180 Ma): las edades AFT del modelo bajan de
  178,7 Ma a 2450 m a 147,5 Ma a 3940 m (80,5 °C hoy), la MTL de 15,36 a 13,78 µm; un grano de He de 12 ppm de eU a
  3700 m tiene 62 Ma mientras los otros quedan cerca de 160–175 Ma. Con la dispersión sorteada: MTL dentro de
  0,10 µm RMS, χ² 1,36 para las edades AFT y 0,68 para las edades He; se señala una edad AFT a 2,2σ.
* **El flujo de calor solo con la termocronología**: desplazado a 0,8 del del modelo, las edades y longitudes AFT lo
  devuelven a 0,996, los granos de He a 1,001, ambos juntos a 1,001.

## Desde un script

```python
m = prj.tempo_example()                                    # ILUSTRATIVO
m.example_thermochronology()                               # análisis ILUSTRATIVOS de su pozo
print(m.thermochron_settings())                            # edad de procedencia, modelo del helio
for s in m.thermochronology():
    print(s["name"], s["tvdss"], s["aft"]["age"], s["aft"]["mtl"], [g["age"] for g in s["grains"]])
c = m.compare_thermochronology()
print(c.rows(), c.misfit(), c.checks())
m.set_thermochron(he_model="farley2000")                   # o source_age_ma=None para granos reiniciados
print(m.fit_thermochronology())                            # las filas en la tabla, el flujo de calor ajustado
m.thermochron_plot(c, "eu.pdf", "tc_eu", sample="ILL-T1-TC-04")

import rockface.api as rf
import numpy as np
r = rf.tempo.thermochron.aft(np.array([20.0, 0.0]), np.array([200.0, 0.0]), dpar=2.0)
print(r["age_ma"], r["mtl_um"])
print(rf.tempo.thermochron.ahe(np.array([12.0, 0.0]), np.array([120.0, 0.0]), 60.0, 28.0)["age_ma"])
```

## Límites y problemas comunes

* **Granos detríticos.** Los sedimentos traen la historia de su área fuente. Granos reiniciados (sin edad de
  procedencia) no pueden ser más antiguos que la roca; una muestra con edades más antiguas que la roca se señala, y
  entonces una edad de procedencia sustituye la historia de la fuente — una sola temperatura constante, no una mezcla
  detrítica real. Las muestras parcialmente reiniciadas, con granos de varias fuentes, se ajustan mejor grano a grano.
* **Una sola población cinética.** El Dpar fija la cinética de toda la muestra; una muestra con granos de composiciones
  muy distintas debe separarse.
* **RDAAM** reproduce la tendencia del daño, pero nuestro cierre para 28 ppm queda unos 3,5 °C por debajo del valor
  publicado; para historias frías bien datadas, la opción Durango es la comparación más conservadora.
* **Las longitudes** están proyectadas en el eje c. Longitudes medidas sin el ángulo con el eje c no son comparables.
* **Helio** de una esfera: granos rotos, zonación de U y Th e implantación desde los vecinos no se modelan.
* Cada corrida de la calibración ejecuta los modelos de todas las filas: una tabla con muchos granos de He hace el
  ajuste más lento (segundos por corrida).

## Cobertura

COVERAGE TMI2 (termocronología: edades y longitudes de trazas de fisión y edades (U-Th)/He en apatito calculadas por
la historia térmica del modelo y comparadas con los datos medidos) — la segunda de las innovaciones de RockFace Tempo,
2.13.0.
