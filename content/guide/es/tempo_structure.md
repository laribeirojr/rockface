# RockFace Tempo: sal, cabalgamientos, secciones restauradas, intrusiones ígneas y refinamiento de la malla

## Para qué sirve

Algunas cuencas no son una pila de capas que solo se hunde: la sal fluye hacia muros y deja soldaduras, las láminas
de cabalgamiento sepultan una columna en un instante, los filones capa cuecen las rocas alrededor y algunos detalles
piden celdas más finas que el resto. La pestaña **Módulos especiales** añade a un modelo:

* **Sal en el tiempo** — el espesor de una capa de sal en edades pasadas, de una tabla o restaurado a la capa uniforme
  en que se depositó; el soterramiento, la temperatura y la presión lo siguen.
* **Láminas de cabalgamiento** — una lámina de roca colocada sobre la columna de una vez y erosionada después, con la
  geoterma en diente de sierra que trae.
* **Secciones restauradas** — una sección a cualquier edad, un horizonte aplanado sobre un datum, con la longitud de
  línea y el acortamiento de cada horizonte.
* **Intrusiones ígneas** — filones capa a una edad en una capa, su calor y la **aureola de contacto** de madurez que
  dejan.
* **Refinamiento local de la malla** — celdas más finas en las capas que las necesitan, y una **ventana refinada** de
  un modelo 3D.

## Antes de empezar

* Un **modelo 1D**, una **sección** o un **modelo 3D** (*RockFace Tempo: litologías y el modelo de cuenca*, *el modelo
  2D en una sección*, *el modelo 3D a partir de mapas*); **Cuenca ILUSTRATIVA**, en la barra, graba modelos
  inventados, con una capa de halita, Top Salt.
* La litología de la capa de sal no debe compactarse (halita, o una sal del proyecto).
* Para una restauración, una sección (modelo 2D).

## Paso a paso

1. Pestaña **Módulos especiales**, **Modelo**: el modelo a cambiar.
2. **Sal**: la capa de sal y cómo cambia su espesor — **tabla de espesores** (filas de edad y espesor; el espesor
   actual cierra la tabla) o **restaurada a una capa uniforme** (una sección o un modelo 3D: la edad en que empieza el
   movimiento y la edad en que termina). **Aplicar y calcular las temperaturas** lo graba en el modelo y muestra la
   nueva historia; **Quitar el movimiento de sal** lo retira.
3. **Cabalgamientos y restauración**: el horizonte en el tope de la columna cuando llega la lámina, la edad, el espesor
   y la litología de la lámina, cuándo empieza su erosión y cuándo desaparece; **Añadir la lámina y calcular**. En una
   sección: la edad y el datum (*la superficie de sedimentos de esa edad* o un horizonte), luego **Restaurar la
   sección**: el panel la dibuja aplanada y el resumen lista la longitud de línea y el acortamiento de cada horizonte.
4. **Intrusiones** (modelo 1D): **+** añade un filón — su capa, edad (Ma), espesor (m) y temperatura del magma (°C);
   **Calcular las aureolas de contacto** dibuja, frente a la distancia al filón, la reflectancia de hoy con y sin el
   filón y la temperatura máxima, y da la extensión de cada aureola arriba y abajo.
5. **Refinamiento**: **+** añade una capa y su tamaño de celda (m); **Aplicar el refinamiento vertical**. En un modelo
   3D, el rectángulo de la ventana y su factor (2 a 10), luego **Crear la ventana refinada**: aparece en la lista un
   modelo 3D propio, con sus columnas tantas veces más cercanas.

## Cómo funciona

* **Sal.** Un evento de sal da el espesor de la capa a varias edades; la historia de soterramiento multiplica las
  celdas de la sal por el espesor de la época sobre el de hoy (la sal no se compacta, así que su espesor sólido es su
  espesor). En una sección o un modelo 3D la tabla es el espesor medio, escalado en cada columna por su espesor actual;
  una **restauración** da a cada columna la media de los espesores de hoy antes del movimiento y la cambia linealmente
  hasta el de hoy después — las columnas representan áreas iguales, así que el volumen de sal es el mismo a toda edad
  (el primer paso de los mapas de paleosal, Hudec & Jackson 2007). Una columna sin sal hoy conserva una soldadura de
  1 m. La sal conduce el calor unas tres veces mejor que la lutita: una sal más gruesa enfría lo que está debajo (Mello
  et al. 1995).
* **Láminas de cabalgamiento.** La lámina es una sección erosionada que llega en 10 mil años: la historia de
  soterramiento la pone sobre la columna, se compacta bajo su propio peso y se erosiona desde la edad dada. Las rocas
  de abajo quedan sepultadas de una vez pero solo se calientan a medida que el calor se difunde, en un tiempo del orden
  de H²/κ: la geoterma en diente de sierra de los terrenos cabalgados (Oxburgh & Turcotte 1974; Deming & Chapman
  1989).
* **Restauración.** La historia de la sección tiene la geometría descompactada de cada columna en cada paso de tiempo.
  Un horizonte de esa edad se aplana sobre un datum por **cizalla simple vertical**: cada columna movida por la
  profundidad del datum en ella, lo que conserva los espesores verticales (Gibbs 1983). **Balance por longitud de
  línea** (Dahlstrom 1969): en el plegamiento por deslizamiento flexural una capa conserva su longitud, así que el
  acortamiento de un horizonte es (L0 − W)/L0, L0 su longitud a lo largo de la sección y W su ancho.
* **Intrusiones.** Un filón de espesor h a Tm (1100 °C) con su calor latente (320 kJ/kg sobre 1100 J/kg/K, sumado
  como una temperatura más alta) se enfría por conducción en rocas de difusividad 10⁻⁶ m²/s: la temperatura sube sobre
  el fondo en (T0 − Tb)/2·[erf((h/2 − x)/(2√(κτ))) + erf((h/2 + x)/(2√(κτ)))] a una distancia x de su centro y un
  tiempo τ después de la intrusión (Jaeger 1964). El fondo es la historia térmica del modelo a la profundidad del filón
  más x, así que el soterramiento y el flujo de calor siguen como antes. El EASY%Ro se integra con el pulso en un eje
  de tiempo refinado de un año a cien tiempos térmicos después de la intrusión, en puntos separados un 2 % del espesor
  del filón, hasta cuatro espesores a cada lado. La aureola es donde la reflectancia de hoy supera la del fondo en más
  de 0,1 %Ro.
* **Refinamiento vertical.** Una capa de la tabla de refinamiento se corta en celdas de su propio tamaño (como máximo
  200 por capa), en modelos 1D, de sección y 3D; los sólidos se ajustan a los espesores actuales como siempre.
* **Ventana refinada.** Una copia del modelo 3D padre — capas, eventos, facies, mapas y configuración — sobre un
  rectángulo dentro de él, con las profundidades leídas de nuevo de las superficies al espaciado más fino, enlazada a
  su padre. Sus lados están cerrados como los de todo modelo, así que hágala más ancha que el detalle que resuelve;
  ``compare`` pone los valores de la ventana junto a los del padre en las columnas del padre dentro de ella.

## Qué se verificó

* **Sal en 1D**: filas de tres y dos veces el espesor de hoy se reproducen a sus edades y se interpolan entre ellas;
  en la sal el gradiente de temperatura es el de la creta de encima por la razón de sus conductividades (dentro de
  15 %, la de la sal más del doble de la de la creta). Una capa de lutita se rechaza (se compacta), y una restauración
  de un modelo 1D también.
* **Restauración de la sal** de la sección ILLUSTRATIVE de 100 a 20 Ma: el volumen de sal es el mismo a 100 Ma, a
  60 Ma y hoy (dentro de 0,1 %), uniforme en las columnas antes del movimiento e igual a la media de hoy.
* **Lámina de cabalgamiento**: 3000 m de lutita colocados a 22 Ma sobre la columna ILLUSTRATIVE sepultan el horizonte
  Base Tertiary más de 2400 m de una vez mientras se calienta menos de 10 °C (28,8 a 32,9 °C); 2 Ma después está más
  de 50 °C más caliente (133 °C).
* **Longitud de línea**: un pliegue sinusoidal de 500 m de amplitud y 10 km de longitud de onda sobre 20 km tiene la
  longitud de su integral elíptica (10⁻⁵) y el acortamiento que sigue; la sección ILLUSTRATIVE restaurada a 50 Ma
  sobre Top Albian queda plana en el datum y conserva todo espesor vertical.
* **Intrusiones**: en el contacto la temperatura salta a (T0 + Tb)/2 y en el centro se queda en T0; un millón de años
  después el pulso desapareció. Un filón de 30 m a 40 Ma en el Top Oligocene ILLUSTRATIVE (roca de caja a 13 °C,
  contacto a 702 °C) deja una aureola de 58 m arriba y 60 m abajo (1,97 veces su espesor); filones de 20 y 40 m dejan
  aureolas en la razón 2,2 — la aureola sigue al filón — y toda aureola cae dentro del 30–200 % del espesor a cada
  lado hallado por Galushkin (1997).
* **Refinamiento**: celdas de 10 m en la roca madre ILLUSTRATIVE (más de cuatro veces más celdas) con su espesor
  actual conservado a 1 cm; una ventana dos veces más fina sobre un cuarto del modelo 3D ILLUSTRATIVE da, columna a
  columna, las mismas temperaturas en las columnas del padre.

## Desde un script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
m.set_salt("Top Salt", rows=[[113.0, 1900.0], [50.0, 1300.0]])
print(m.thermal().horizon("Base Salt"))
m.remove_salt("Top Salt")
m.set_intrusions([{"layer": "Top Oligocene", "age_ma": 40.0, "thickness_m": 30.0}])
a = m.aureoles().aureoles[0]
print(a.contact_t, a.above_m, a.below_m, a.ratio)
m.set_refinement({"Base Salt": 10.0})
s = prj.tempo_section_example()
s.set_salt("Top Salt", mode="restore", from_ma=100.0, to_ma=20.0)
r = s.restore(age=50.0, datum="Top Albian")
print([(x["horizon"], x["shortening"]) for x in r.lengths])
b = prj.tempo_model3d_example()
w = b.refined_window([400000, 7600000, 420000, 7620000], factor=2)
```

## Límites y problemas comunes

* La sal se mueve como se indicó (una tabla o una restauración); su flujo no se calcula, y la geometría de las capas de
  encima viene de las superficies de hoy.
* Una lámina de cabalgamiento es un evento de la columna: la historia de la lámina antes de llegar y la geometría de
  la falla no se modelan; la lámina llega con la compactación de su propio peso.
* La restauración es cizalla vertical sobre la sección descompactada: sin deslizamiento flexural de los horizontes,
  sin restaurar el rechazo horizontal de las fallas.
* La intrusión es conductiva, instantánea y en rocas de difusividad uniforme; los fluidos, el calor de las reacciones
  y del agua de poro hirviendo y muchos filones que interactúan no se modelan. La aureola se muestra aparte, sin
  sumarse a la madurez del modelo.
* Una ventana refinada es un modelo aparte de lados cerrados; no devuelve sus resultados al padre.

## Cobertura

COVERAGE PMH1 (sal: mapas de paleosal, movimiento de la sal), PMH2 (intrusiones ígneas), PMH3 (paleosecciones y
reconstrucciones estructurales, cinturones de cabalgamiento) y PMC9 (refinamiento local de la malla) — RockFace Tempo
2.10.0.
