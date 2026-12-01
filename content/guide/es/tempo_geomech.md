# RockFace Tempo: geomecánica, hidratos de gas y almacenamiento de CO₂

## Para qué sirve

Un modelo de cuenca ya conoce el soterramiento, la porosidad, el esfuerzo vertical y la presión de poro de cada roca a
lo largo del tiempo. La pestaña **Módulos especiales** los convierte en tres respuestas:

* **Geomecánica** — las propiedades elásticas de cada celda (módulo de Young, coeficiente de Poisson, coeficiente de
  Biot, Vp, Vs e impedancia), su resistencia (resistencia a la compresión simple y ángulo de fricción), los esfuerzos
  horizontales con deformaciones tectónicas ajustadas a pruebas de leak-off, dónde la roca rompe por corte o por
  tracción, su deformación por compactación y la **ventana de peso de lodo** de un pozo vertical en el lugar del
  modelo; la presión de poro de un registro sónico o de resistividad por el método de Eaton, desde un script.
* **Hidratos de gas** — la zona bajo el fondo marino donde el hidrato de metano es estable, en cada paso de tiempo de
  un modelo 1D, una sección o un modelo 3D.
* **Almacenamiento de CO₂** — el diagrama de fases del CO₂ y su densidad con la profundidad, el recurso de
  almacenamiento de una formación salina y el CO₂ inyectado en un punto de un mapa de profundidad, que sube, llena las
  trampas y se derrama.

## Antes de empezar

* Un **modelo 1D** con su historia de presión (*RockFace Tempo: presión y compactación*): los esfuerzos vienen de
  ella. **Cuenca ILUSTRATIVA**, en la barra, graba una inventada.
* Para los hidratos, un modelo bajo el mar (su lámina de agua viene de la paleobatimetría de la historia de
  soterramiento); una sección o un modelo 3D dan la zona en cada una de sus columnas.
* Para la inyección de CO₂, un **mapa de profundidad** del tope de la formación de almacenamiento en el proyecto (sirve
  la estructura ILLUSTRATIVE de *RockFace Tempo: migración, acumulaciones y las fases del petróleo*).

## Paso a paso

1. Pestaña **Módulos especiales**, **Modelo**: el modelo 1D (una sección o un modelo 3D para los hidratos).
2. **Geomecánica**: las deformaciones tectónicas εh y εH (‰, compresión positiva; 0 en una cuenca relajada), la altura
   de la mesa rotaria sobre el mar, el coeficiente de Biot en los esfuerzos (*1*, la elección usual, o *de la física de
   rocas*). Escriba pruebas de leak-off en **Esfuerzos mínimos medidos** (TVDSS, MPa) y pulse **Ajustar las
   deformaciones tectónicas a los esfuerzos medidos**, o **Calcular esfuerzos y ventana de lodo**. Los paneles muestran
   los esfuerzos y el índice de rotura, la **ventana de peso de lodo** (presión de poro, colapso de la pared, esfuerzo
   mínimo, ruptura, la ventana segura sombreada) y las propiedades elásticas con la profundidad; el resumen da las
   medias de cada capa.
3. **Hidratos**: el agua de poro (*agua de mar* o *agua dulce*) y si se suma la sobrepresión; **Calcular la zona de
   estabilidad de hidratos en el tiempo**. Los paneles muestran el espesor de la zona en el tiempo (a lo largo de la
   sección, en una sección) y la temperatura de hoy junto a la temperatura de disociación.
4. **Almacenamiento de CO₂**: la lámina de agua, la temperatura del fondo marino, el gradiente y una profundidad;
   **Fase y densidad del CO₂ con la profundidad** dibuja el diagrama de fases con el camino de la columna y la
   densidad. Para el **Recurso de almacenamiento**, área, espesor bruto, porosidad, profundidad y litología de la
   formación (y su propia eficiencia si la tiene). Para una **inyección**, el mapa de profundidad, el punto, la masa en
   Mt y la presión de entrada del sello; **Inyectar y dejar migrar el CO₂** lista las trampas que llena, su fase y
   densidad, y dibuja el mapa.
5. **Exportar la tabla (CSV)…** graba el último resultado: la columna de esfuerzos y pesos de lodo, la zona en el
   tiempo, el perfil de densidad.

## Cómo funciona

* **Propiedades elásticas.** Cada litología es un mineral o una mezcla de minerales: cuarzo (K 36,8 GPa, G 44,0 GPa)
  en la arenisca, calcita (76,8 y 32,0) en la creta, un mineral efectivo de lutita (25,0 y 12,0) en la lutita, halita
  (24,8 y 14,9), un granito (53 y 33, valor redondo) en el basamento; las mezclas por el promedio de Hill (Mavko,
  Mukerji & Dvorkin, *The Rock Physics Handbook*). El armazón seco se ablanda linealmente con la porosidad hasta nada
  en la porosidad crítica φc (Nur et al. 1998: 0,40 en la arenisca, 0,60 en la creta, 0,05 en la roca cristalina; la
  lutita usa su porosidad deposicional), de modo que K_seco = Km·(1 − φ/φc) e igual G_seco; el coeficiente de Biot es
  1 − K_seco/Km; la roca llena de agua sigue a Gassmann (1951). De ahí E, ν, Vp, Vs y la impedancia.
* **Esfuerzos.** Sv y la presión de poro vienen de la historia de presión. Los esfuerzos horizontales siguen el modelo
  poroelástico de una capa confinada lateralmente con deformaciones tectónicas (Thiercelin & Plumb 1994):
  Shmin = ν/(1 − ν)·(Sv − α·Pp) + α·Pp + E/(1 − ν²)·(εh + ν·εH), y SHmax con las deformaciones intercambiadas; α = 1 por
  defecto (la forma de Eaton 1969). La sal fluye: en la halita el esfuerzo es Sv en todas las direcciones. Shmin es
  lineal en las deformaciones, así que el ajuste a las pruebas de leak-off es exacto en un paso.
* **Resistencia y rotura.** UCS a partir de la porosidad por Chang, Zoback & Khaksar (2006): arenisca 277·exp(−10φ)
  MPa, lutita 2,922·φ^−0,96, creta 135,9·exp(−4,8φ); halita 25 MPa y basamento 150 MPa son valores redondos. Ángulo
  de fricción 57,8 − 105φ grados en la arenisca, 31° (μ = 0,6, Byerlee 1978) en las demás; resistencia a la tracción
  UCS/10. El índice de rotura es (σ1 − q·σ3)/UCS, en esfuerzos efectivos, con q = (1 + sen φf)/(1 − sen φf): 1 o más es rotura por corte; Pp
  por encima de Shmin más la resistencia a la tracción es fracturamiento por tracción.
* **Ventana de peso de lodo** de un pozo vertical: el límite inferior es el mayor entre la presión de poro y la
  presión que evita que la pared rompa por corte, (3·SHmax − Shmin − UCS + (q − 1)·Pp)/(1 + q) (esfuerzos de Kirsch en
  la pared y Mohr–Coulomb; Zoback, *Reservoir Geomechanics*, 2007); el límite superior es el esfuerzo mínimo
  (pérdidas), con la presión de ruptura 3·Shmin − SHmax − Pp + T0 al lado. Los pesos de lodo son presiones divididas
  por la profundidad bajo la mesa rotaria.
* **Deformación**: la deformación por compactación de cada celda desde su depósito, 1 − (1 − φ0)/(1 − φ).
* **Presión de poro por registros** (Eaton 1975): Pp = Sv − (Sv − Ph)·(Δtn/Δt)³ en el sónico, (R/Rn)^1,2 en la
  resistividad; la tendencia normal es una exponencial ajustada en un intervalo que usted elige como de presión
  normal.
* **Estabilidad de los hidratos.** El hidrato de metano en agua de mar se disocia en 1/T = 3,79·10⁻³ −
  2,83·10⁻⁴·log10 P (T en K, P en MPa; Dickens & Quinby-Hunt 1994, medido entre 2,5 y 10 MPa), unos 1,1 K más caliente
  en agua dulce. En cada paso de tiempo la temperatura de la columna (la historia térmica) se compara con esa curva a
  la presión de la columna (hidrostática más la atmósfera, o la presión de poro con su sobrepresión): la zona va del
  fondo marino hasta donde la temperatura alcanza la curva. Un aviso dice cuándo la base queda más allá de los 10 MPa
  medidos.
* **CO₂.** El diagrama de fases usa las ecuaciones auxiliares de Span & Wagner (1996): punto triple 216,592 K y
  0,51795 MPa, punto crítico 304,1282 K y 7,3773 MPa, las curvas de presión de vapor, de sublimación y de fusión. La
  densidad viene de la ecuación de Peng–Robinson del módulo PVT con el CO₂ como componente y una traslación de volumen
  ajustada por RockFace a las densidades tabuladas por Span & Wagner.
* **Recurso de almacenamiento** por el método volumétrico del US-DOE (Goodman et al. 2011): G = A·h·φ·ρ·E con la
  eficiencia E de su estudio de Monte Carlo — clásticas 0,51 % (P10) a 5,4 % (P90), dolomía 0,64 a 5,5 %, caliza 0,40
  a 4,1 %.
* **Inyección**: el CO₂ es un componente flotante sobre el mapa de profundidad, movido como el petróleo en la
  migración en un mapa (trayectorias, trampas que se llenan y derraman, un sello de presión de entrada dada), con su
  fase y densidad en la cresta de cada trampa.

## Qué se verificó

* **Física de rocas**: el Vp de la arenisca saturada de agua a porosidades 0,10, 0,20 y 0,25 dentro de 6 % de las
  areniscas limpias de Han (1986) a 40 MPa (4,65 km/s frente a 4,47 a 0,20); halita a 4,55 km/s; sin poros, Gassmann
  devuelve el mineral; el coeficiente de Biot es igual a φ/φc.
* **Resistencia y rotura**: las leyes de Chang reproducidas; en la pared de un pozo bajo esfuerzo isótropo la presión
  de colapso cumple Kirsch y Mohr–Coulomb exactamente; la presión de ruptura es 3·Shmin − SHmax − Pp + T0.
* **Esfuerzos**: sin deformación tectónica, Shmin − Pp = ν/(1 − ν)·(Sv − Pp) en toda roca y Shmin = Sv en la sal; una
  prueba de leak-off 4 MPa sobre el esfuerzo relajado se ajusta exactamente con las deformaciones; el límite inferior
  de la ventana nunca queda bajo la presión de poro.
* **Eaton**: un sónico hecho a partir de una presión de poro conocida (sobrepresionada bajo 2500 m) la devuelve con
  10⁻⁶ MPa.
* **Hidratos**: la curva reproduce las medidas en agua de mar de Dickens & Quinby-Hunt (2,76 MPa, 272,4 K; 3,45 MPa,
  275,0 K) dentro de 0,5 K. Un margen como la Blake Ridge (2770 m de agua, 3 °C, 40 °C/km) tiene la base a 541 m bajo
  el fondo marino, donde la geoterma encuentra la curva; con el fondo 20 °C más caliente no hay zona. La cuenca
  ILLUSTRATIVE (1800 m de agua, 4 °C en el fondo) tiene hoy una zona de 262 m de espesor, 252–277 m a lo largo de su
  sección.
* **CO₂**: presión de vapor a 0 °C 3,485 MPa (tabla de Span & Wagner: 3,4851); el hielo seco sublima a 1 atm cerca de
  −78,5 °C; frente a la tabla 35 de Span & Wagner a 10 y 20 MPa, de 300 a 400 K, la densidad queda dentro de 3 % en
  media cuadrática y de 7 % en el peor caso (a 10 MPa y 310 K, junto al punto crítico). 5 Mt inyectadas en la
  estructura ILLUSTRATIVE llenan una trampa (cresta a 2547 m, 7 km²) como fluido supercrítico de unos 700 kg/m³, con la
  masa balanceada a 10⁻¹⁵. Una formación de 100 km², 50 m y 20 % de porosidad guarda de 3,6 a 37,8 Mt a 700 kg/m³.

## Desde un script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
g = m.geomech()
for r in g.layers():
    print(r["layer"], round(r["e"], 1), round(r["nu"], 2), round(r["ucs"]), round(r["failure"], 2))
w = m.mud_window()
print(w["z"][:5], w["emw_pp"][:5], w["emw_upper"][:5])
m.set_geomech(calibration=[[3500.0, 45.0]])
print(m.calibrate_geomech())
m.write_geomech_csv("esfuerzos.csv")
m.special_plot(g, "ventana.pdf", "geomech_window")
hz = m.hydrate_zone()
print(hz.thickness[0, -1], hz.base[0, -1])
print(prj.co2_phase(40, 10), prj.co2_density(50, 20))
print(prj.co2_capacity(100, 50, 0.2, 700))
mr, resumen = prj.co2_inject(prj.migration_example_map(), [(20000, 20000, 5.0)])
print(resumen)
```

## Límites y problemas comunes

* Las propiedades elásticas son las de un armazón seco por la porosidad crítica de Nur, un límite superior de rigidez:
  las areniscas limpias quedan con un coeficiente de Poisson bajo (unos 0,07), y su esfuerzo de deformación uniaxial
  queda cerca de la presión de poro. Indique el coeficiente de Poisson de una litología
  (``set_geomech(poisson={...})``) o ajuste las deformaciones tectónicas a esfuerzos medidos.
* Los esfuerzos son vertical y horizontales (un esfuerzo principal vertical); la ventana es la de un pozo vertical, sin
  la orientación de los esfuerzos horizontales y sin la química de las lutitas.
* Las leyes de resistencia son correlaciones globales; la calibración local con ensayos en núcleo es siempre mejor.
* La curva de hidrato es la del metano en agua de mar; otros gases, la salinidad cambiada por la formación del hidrato
  y el aporte de metano no se modelan — la zona es donde el hidrato puede existir.
* La densidad del CO₂ viene de una ecuación de estado, no de la ecuación de referencia; la disolución en la salmuera,
  el entrampamiento residual y la mineralización no se modelan en la inyección.

## Cobertura

COVERAGE PMB5 (propiedades elásticas para geomecánica), PMH5 (geomecánica: esfuerzo y deformación, rotura de la roca,
presión de poro, peso de lodo), PMH4 (estabilidad de hidratos de gas en el tiempo) y PMH6 (almacenamiento de CO₂:
inyección de componente, diagrama de fases) — RockFace Tempo 2.10.0.
