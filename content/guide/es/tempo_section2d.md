# RockFace Tempo: el modelo 2D en una sección

## Para qué sirve

Un modelo 1D cuenta la historia de un punto. Un **modelo de sección** cuenta la historia de una línea entera a través
de la cuenca: capas que se adelgazan, se acuñan o cambian de facies, una almohada de sal, una erosión más profunda de
un lado, un flujo de calor que cambia a lo largo de la línea. El calor y el agua no se mueven solo hacia arriba y hacia
abajo: también se mueven hacia el lado, de una columna caliente a una fría, de una lutita sobrepresurizada a una que
drena. La pestaña **Sección (2D)** arma el modelo a lo largo de una línea y corre el soterramiento, la temperatura, la
madurez, la presión y la generación de toda la sección en el tiempo. Ofrece:

* la **línea** por pozos (las profundidades amarradas a sus topes) o por puntos, cortada en **columnas** a un
  espaciado regular;
* las profundidades de los horizontes por las **superficies** del proyecto o por **picados de profundidad** leídos de
  un CSV (de una interpretación sísmica o de otra fuente);
* **facies por región** (la litología de una capa cambia a lo largo de la línea), una **erosión** cuyo espesor cambia
  a lo largo de la línea y **condiciones de contorno a lo largo de la línea**: el factor de estiramiento de un rift, el
  flujo de calor y la paleobatimetría;
* calor y sobrepresión **acoplados entre las columnas** (2D), o cada columna por separado (multi-1D), para comparar;
* la sección a cualquier edad coloreada por capa, litología, temperatura, reflectancia de vitrinita, sobrepresión,
  porosidad o tasa de transformación, y cualquiera de esos valores a lo largo de los horizontes.

## Antes de empezar

* Los horizontes con sus edades, las superficies de profundidad y los pozos con sus topes (*RockFace Tempo: el modelo
  de la tierra, los pozos y la estratigrafía*), y un modelo 1D con litologías, papeles, eventos y ajustes (*RockFace Tempo: litologías y el modelo de
  cuenca* y las páginas siguientes): una sección parte de un modelo 1D y toma sus capas y ajustes.
* La **cuenca ILLUSTRATIVE** ya tiene una sección ILLUSTRATIVE por los pozos T2, T1 y T5 (32 km, una columna cada
  2 km), con cambios laterales inventados: la arenisca arcillosa del Mioceno pasa a lutita más allá de 22 km, la lutita
  oligocena erosionada tiene 450 m en el noroeste y 150 m en el sureste, y el rift está estirado por 2,2 en el noroeste
  y 1,8 en el sureste.

## Paso a paso

1. Pestaña **Sección (2D)**: elija el **modelo de sección**, o **Nueva sección…**: un nombre, el modelo 1D del que
   salen las capas y los ajustes, el **espaciado de las columnas** y la línea — marque los pozos en el orden de la
   lista, o escriba puntos como `x, y; x, y` en el sistema de coordenadas del proyecto.
2. La línea se describe sobre las tablas: su longitud, el número de columnas, su espaciado, los pozos en ella y el
   número de picados de profundidad. Cambie el **espaciado de las columnas** para muestrear la línea de nuevo.
3. **Calor y presión**: *acoplados entre las columnas (2D)* o *cada columna por separado (multi-1D)*.
4. **Picados de profundidad (CSV)…** lee un archivo con las columnas `horizon`, `distance_m` y `depth_m` (TVDSS); los
   horizontes con picados los siguen, los demás mantienen las superficies. **Volver a las superficies** quita los
   picados.
5. **Facies por región**: una fila por región — la capa, desde y hasta (km a lo largo de la línea) y la litología
   allí.
6. **Erosión a lo largo de la línea**: filas con el horizonte erosionado, la distancia (km) y el espesor erosionado
   allí (m), interpoladas entre las filas; donde es cero la erosión no ocurre.
7. **Condiciones de contorno a lo largo de la línea**: filas con la condición, la distancia (km) y el valor — el factor
   de estiramiento β (un número, para un rift), o una tabla `edad: valor; edad: valor` para el flujo de calor (Ma:
   mW/m²) o la paleobatimetría (Ma: m). Entre dos filas los valores se interpolan; antes de la primera y después de la
   última se mantienen.
8. **Guardar y calcular**. La sección corre columna por columna (unos segundos por columna); el resumen da el rango
   de temperatura en el tope de cada capa y de la tasa de transformación de las rocas generadoras a lo largo de la
   línea hoy, y los avisos con el número de columnas donde valen.
9. En los dos paneles elija la **figura** — la sección coloreada por una magnitud, o una magnitud a lo largo de los
   horizontes — y mueva el control de **edad** para ver la sección en cualquier paso de tiempo; **Guardar el
   gráfico…** la escribe en PDF, DXF, SVG o PNG. **Exportar la sección hoy (CSV)…** escribe, por columna, la
   profundidad, la temperatura, el %Ro y la sobrepresión de cada horizonte.

## Cómo funciona

* **La línea y sus columnas.** La línea se corta en columnas igualmente espaciadas a lo largo de ella, cada una en su
  posición en el mapa. En cada columna la profundidad de cada horizonte viene de su superficie; en los pozos de la
  línea, la diferencia entre el tope y la superficie se reparte a lo largo de la línea por interpolación lineal entre
  los pozos y se mantiene antes del primero y después del último, de modo que la sección respeta los topes. Los picados
  de un horizonte, interpolados a lo largo de la línea, toman el lugar de su superficie. Un horizonte por encima del
  que está sobre él da allí una capa sin espesor (un aviso).
* **Cada columna** es un modelo 1D: las capas con los espesores y las litologías de la columna, las erosiones con su
  espesor allí, la lámina de agua de la columna (la tabla del modelo 1D escalada para terminar en la lámina de agua
  actual de la columna, o los controles a lo largo de la línea), su flujo de calor (los controles, el β a lo largo de
  la línea, o el mapa de flujo de calor del proyecto leído en la columna). La compactación es vertical, como en 1D;
  todas las columnas comparten sus pasos de tiempo.
* **Calor en 2D.** Cada paso de tiempo resuelve, de forma implícita, la conducción de la 2.3.0 en cada columna y entre
  las celdas de columnas vecinas. Dos celdas de columnas vecinas intercambian calor por la parte de sus lados que se
  superpone en profundidad: por unidad de área de la columna la conductancia es la superposición × la media armónica de
  las dos conductividades ÷ el cuadrado del espaciado de las columnas. Es el flujo de dos puntos de los volúmenes
  finitos en una malla cuyas columnas no se alinean en profundidad (Hantschel & Kauerauf 2009). Los extremos de
  la sección están cerrados: ni calor ni agua los cruzan. La conductividad es la misma en todas las direcciones.
* **Sobrepresión en 2D.** El flujo de compactación de la 2.4.0 en cada columna y, del mismo modo, el flujo entre las
  celdas superpuestas de columnas vecinas con la conductancia hidráulica k/μ. El flujo lateral lo mueve solo la
  sobrepresión, ya que la presión hidrostática depende solo de la profundidad. Los espesores de sólido de todas las
  columnas se corrigen juntos hasta que la corrida acoplada reproduce cada espesor actual (y cada espesor erosionado al
  comenzar su erosión) a 1 m.
* **Madurez y generación** de la 2.3.0 y la 2.5.0 en cada columna, sobre las temperaturas en 2D.
* **Multi-1D.** Con cada columna por separado, cada columna corre exactamente como un modelo 1D: la mirada rápida, y
  la referencia que muestra lo que el acoplamiento cambia.

## Qué se verificó

* **Conducción 2D estacionaria** contra la forma cerrada de un bloque calentado desde abajo por un flujo de calor que
  cambia a lo largo de él como un coseno (tope a temperatura fija, lados cerrados): la parte lateral de la temperatura
  concuerda dentro de 1·10⁻⁵ de su tamaño.
* **Columnas idénticas dan la respuesta 1D**: una sección cuyas columnas son todas iguales tiene, en cada columna, las
  temperaturas del modelo 1D hasta 10⁻⁷ °C y su sobrepresión hasta 1 Pa.
* **El acoplamiento reparte los cambios laterales**: en la sección ILLUSTRATIVE el cambio de facies del Mioceno a 22 km
  produce un escalón de 10,4 °C entre dos columnas en el tope de la roca generadora cuando cada columna corre por
  separado, y de 2,5 °C cuando el calor pasa entre ellas; la sobrepresión bajo la sal varía menos a lo largo de la
  línea (28,0–29,6 MPa contra 27,8–30,8 MPa).
* **La sección**: las profundidades en los pozos T2 y T5 son iguales a sus topes; la erosión, las facies y el factor
  de estiramiento de cada columna siguen los valores a lo largo de la línea; la tasa de transformación de la roca
  generadora va de 42 a 54 % a lo largo de la línea hoy.

## Desde un script

```python
s = prj.tempo_section_example()                            # ILLUSTRATIVE
sh = s.section()                                           # acoplado (2D)
print(sh.horizon_values("Base Salt", "temperature"))      # °C por columna hoy
one = s.section(coupling="1d")                             # cada columna por separado
s.write_plot("seccion.pdf", kind="section_temperature", age=66, lang="es")
s.write_plot("a_lo_largo.svg", kind="along_tr", lang="es")
n = prj.new_section("ILLUSTRATIVE linea", points=[(405000, 7615000), (435000, 7615000)], spacing_m=2000,
                    like=prj.tempo_example())
n.set_picks("picados.csv")
n.set_facies("Top Miocene", [(15000, 30000, "shale")])
n.set_lateral(heat_flow=[{"distance_m": 0, "table": [(0, 55)]}, {"distance_m": 30000, "table": [(0, 70)]}])
n.write_section_csv("seccion_hoy.csv")
```

## Límites y problemas comunes

* Una sección tarda unos segundos por columna; un espaciado fino en una línea larga multiplica el tiempo.
* Las columnas son verticales y quedan en sus posiciones en el mapa: fallas que desplazan la roca hacia el lado, sal
  que fluye y restauración estructural vienen con los módulos especiales (2.10.0).
* La conductividad y la permeabilidad son las mismas en todas las direcciones (aún sin anisotropía), y el flujo
  lateral usa la superposición de las celdas, una aproximación donde las capas buzan mucho.
* Los extremos de la sección están cerrados; el calor o el agua que saldrían por ellos quedan dentro.
* Los datos medidos de un pozo no se comparan con la sección (las columnas de los pozos llegan con el modelo 3D y los
  pozos extraídos de él, 2.7.0).
* La migración del petróleo expulsado a lo largo de la sección llega en la 2.8.0–2.9.0.

## Cobertura

COVERAGE PMA6 (el modelo 2D en una sección: geometría, facies por región, condiciones de contorno) y PMC8 en parte
(multi-1D y la simulación completa en 2D; 3D en la 2.7.0) — RockFace Tempo 2.6.0.
