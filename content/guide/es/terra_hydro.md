# RockFace Terra: las calculadoras de hidrogeología

## Para qué sirve

Los cálculos de campo y de oficina de una investigación hidrogeológica o ambiental, en la pestaña **Calculadoras →
Hidrogeología**: los **materiales** de un pozo, la **purga** antes del muestreo, el **gradiente hidráulico** y el flujo
a partir de dos o tres pozos, los ensayos **Lefranc** y **slug**, el **ensayo de bombeo** (Cooper–Jacob y Theis), el
**caudal** de un pozo, el **ensayo escalonado**, la **interferencia** entre pozos, la distancia entre **tumbas y el
nivel freático**, la **infiltración de doble anillo**, la **nivelación geométrica** y el ensayo de **percolación**.

## Antes de empezar

Nada: las calculadoras usan los números escritos. Las listas (tiempos, abatimientos, niveles) son números separados
por espacios; pozos y estaciones son grupos separados por espacios con sus valores unidos por "/" (por ejemplo
`0/0/10 100/0/9`).

## Paso a paso

1. Abra **Calculadoras** y la subpestaña **Hidrogeología**.
2. Complete el cuadro del cálculo; **Calcular** escribe la respuesta debajo. Un valor faltante o imposible da "?" o el
   motivo.

## Opciones

| Calculadora | Campos |
|---|---|
| Materiales del pozo | Ø de la perforación y Ø exterior del tubo (mm); longitudes de prefiltro, bentonita y lechada (m) |
| Volumen de purga | Ø interior del tubo (mm), profundidad del pozo y del agua (m), caudal de la bomba (L/min), número de volúmenes |
| Gradiente hidráulico y flujo | Pozos x/y/carga; k (m/s) y porosidad efectiva para el flujo de Darcy y la velocidad real |
| Ensayo Lefranc | Longitud ensayada y Ø del sondeo (m); Q y H a carga constante, o tiempos, cargas y Ø del tubo a carga variable |
| Ensayo slug | Tiempos (s), desplazamientos (m), radio del tubo, longitud del filtro y radio de la perforación (m) |
| Ensayo de bombeo | Tiempos (s), abatimientos (m), Q (m³/h), distancia r al pozo bombeado (m) |
| Caudal del pozo | Un tambor (volumen, tiempo), un orificio libre (Ø, carga) o el chorro de un tubo horizontal lleno (Ø, x, y) |
| Ensayo escalonado | Los caudales y los abatimientos de los escalones |
| Interferencia | Pozos bombeados x/y/Q (m³/h), el punto, T, S y el tiempo de bombeo (h) |
| Cementerio | Cota del terreno, profundidad del fondo de la tumba, profundidad del nivel más alto (m), k del suelo (cm/s) |
| Doble anillo | Tiempos (min) y niveles del anillo interior (cm) |
| Nivelación geométrica | Cota de la referencia, lecturas atrás/adelante por estación, la cota conocida del último punto y la longitud (km) |
| Percolación | Tiempos (min) y descensos (cm) |

## Cómo funciona

* **Materiales**: el volumen anular π/4·(D² − d²)·L más 10 % de pérdida; densidades 1,6 (arena del prefiltro), 1,1
  (pellets de bentonita) y 1,8 t/m³ (lechada); bolsas de 25 kg.
* **Purga**: un volumen del pozo π·r²·h de la columna de agua; tres volúmenes por defecto (purga por volúmenes del
  pozo; siga el plan de muestreo del trabajo).
* **Gradiente**: con tres pozos, el plano por las cargas, i = |∇h| y el azimut de −∇h; con dos, la diferencia de carga
  sobre la distancia. Flujo de Darcy q = k·i; velocidad real v = q/nₑ.
* **Lefranc** (Hvorslev 1951): k = Q/(F·H) a carga constante; k = A·ln(H₁/H₂)/(F·Δt) a carga variable, con el factor
  de forma F = 2πL/ln(L/D + √(1 + (L/D)²)).
* **Slug** (Hvorslev 1951): T₀ por la recta de ln(h/h₀) en el tiempo; K = rc²·ln(Le/R)/(2·Le·T₀).
* **Ensayo de bombeo**: Cooper & Jacob (1946) en la segunda mitad de las lecturas, T = 2,30Q/(4π·Δs),
  S = 2,25·T·t₀/r², con el u de la primera lectura usada (válido para u < 0,05); Theis (1935) ajustado a todas las
  lecturas por mínimos cuadrados, W(u) = E₁(u).
* **Caudal**: tambor, Q = V/t; orificio, Q = Cd·A·√(2gh), Cd = 0,61; chorro, Q = A·x·√(g/2y).
* **Ensayo escalonado** (Jacob 1947): s/Q = B + C·Q; pérdida en el pozo C·Q² y eficiencia B·Q/s de cada escalón.
* **Interferencia**: abatimientos de Cooper–Jacob de cada pozo dentro de su radio de influencia R = 1,5·√(T·t/S),
  sumados.
* **Cementerio**: Resolución CONAMA 335/2003 (Brasil), modificada por la 368/2006 — el fondo de las tumbas al menos
  1,5 m sobre el nivel freático más alto, 10 m donde el suelo es más permeable que 10⁻⁵ cm/s.
* **Doble anillo**: la tasa del anillo interior en cada intervalo; la tasa final es la media de las tres últimas.
* **Nivelación**: cotas por lecturas atrás y adelante; el error de cierre contra la cota conocida, la tolerancia
  12 mm·√k (k en km) y el error repartido en proporción a las estaciones.
* **Percolación**: el tiempo por centímetro de las últimas lecturas y el coeficiente de infiltración Ci = 490/(t + 2,5)
  L/m²·día, un ajuste de la curva de la norma usado en la literatura — **verifíquelo con la curva de la NBR 17076**
  antes de usarlo en un proyecto.

## Desde un script

```python
rf.hydro.well_materials(150, 60, 5.0, 0.5, 0.3)
rf.hydro.purge(50, 6.0, 2.0, flow_l_min=2)
rf.hydro.gradient([(0, 0, 10.0), (100, 0, 9.0), (0, 100, 10.0)], k_m_s=1e-5, porosity=0.25)
rf.hydro.theis_fit(tiempos_s, abatimientos_m, q_m3_s=0.0056, r_m=30)
rf.hydro.step_test([5, 10, 15, 20], [1.1, 2.4, 3.9, 5.6])
rf.hydro.grave_check(100, 2.0, 4.0, k_cm_s=1e-4)
rf.hydro.levelling(100.0, [("P1", 1.5, 1.2), ("P2", 1.4, 1.6)], closes_on_m=99.999, length_km=0.4)
```

## Límites y problemas comunes

* Cooper–Jacob vale solo a tiempos largos: verifique u < 0,05 en la respuesta; si no, use el resultado de Theis.
* Los análisis suponen un acuífero confinado, homogéneo e infinito (Theis, Cooper–Jacob) o un suelo uniforme alrededor
  de la cavidad (Lefranc, Hvorslev); acuíferos semiconfinados, libres o limitados requieren sus propios métodos.
* El coeficiente de percolación está marcado A CONFERIR: el ajuste no es el texto de la norma.

## Cobertura

COVERAGE EF2 (materiales del pozo), EF7 (purga), EF8 (gradiente y flujo), EF10 (Lefranc y slug), EF11 (ensayo de
bombeo), EF12 (caudal), EF13 (ensayo escalonado), EF14 (interferencia), EF15 (cementerios, CONAMA 335/2003), EF17
(doble anillo), EF18 (nivelación), EF19 (percolación) — RockFace Terra 1.8.0.
