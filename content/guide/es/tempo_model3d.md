# RockFace Tempo: el modelo 3D a partir de mapas

## Para qué sirve

Una sección cuenta la historia a lo largo de una línea. Un **modelo 3D** cuenta la historia de un área entera de la
cuenca: la roca generadora está madura en el sureste profundo e inmadura en el alto del noroeste, un cambio de facies
cruza el bloque, la erosión es más profunda en un flanco, el rift se estiró más de un lado. El calor y el agua se
mueven en todas las direcciones, no solo a lo largo de una línea. La pestaña **Modelo 3D** arma el modelo a partir de
los mapas del proyecto y corre el soterramiento, la temperatura, la madurez, la presión y la generación de todo el
bloque a lo largo del tiempo. Ofrece:

* una **malla de columnas** sobre un rectángulo del mapa, con las profundidades de los horizontes leídas de las
  **superficies de profundidad del proyecto atadas a los topes de los pozos**;
* **facies por polígono** y **mapas de facies** (una malla de códigos y una leyenda de código a litología);
* **condiciones de contorno a partir de mapas**: la paleobatimetría y el flujo de calor como mapas a edades, el factor
  de estiramiento de un rift y el espesor de una erosión como mapas;
* calor y sobrepresión **intercambiados con las columnas vecinas** (3D), o cada columna por separado (multi-1D);
* el trabajo que cada columna hace por sí sola corriendo en **varios núcleos**;
* la **calibración de un modelo 1D adoptada** por los modelos 2D y 3D, y los **pozos extraídos** del bloque y
  comparados con sus mediciones;
* a cualquier edad, **mapas** de una magnitud en un horizonte con contornos y los pozos, un **bloque diagrama**
  oblicuo y **cortes** oeste–este o sur–norte; el bloque en **VTK** para visores 3D y un CSV de los mapas hoy.

## Antes de empezar

* Los horizontes con sus edades, una **superficie de profundidad para cada horizonte** y los pozos con sus topes
  (*RockFace Tempo: el modelo de la tierra, los pozos y la estratigrafía*), y un modelo 1D con litologías, papeles,
  eventos y ajustes (*RockFace Tempo: litologías y el modelo de cuenca* y las páginas siguientes): un modelo 3D parte
  de un modelo 1D y toma sus capas y ajustes.
* Los mapas que quiera usar, como mallas del proyecto (*Superficies*): los códigos de facies, la lámina de agua o el
  flujo de calor a algunas edades, el factor de estiramiento, el espesor erosionado.
* La **cuenca ILLUSTRATIVE** ya tiene un modelo 3D ILLUSTRATIVE sobre todo su bloque de 40 × 40 km, una columna cada
  8 km (6 × 6), con mapas inventados: el factor de estiramiento del rift de 2,2 en el noroeste a 1,8 en el sureste, la
  lutita oligocena erosionada de 450 m a 150 m en el mismo sentido, y la arenisca arcillosa del Mioceno que pasa a
  lutita dentro de un polígono al este.

## Paso a paso

1. Pestaña **Modelo 3D**: elija el **modelo 3D**, o **Nuevo modelo 3D…**: un nombre, el modelo 1D del que toma las
   capas y los ajustes, el **espaciado de las columnas** y el rectángulo (bordes oeste, sur, este y norte; al
   principio donde todos los horizontes tienen superficie).
2. La malla se describe sobre las tablas: el número de columnas en cada dirección, su espaciado y el tamaño del
   bloque. Cambie el **espaciado de las columnas** para muestrear el bloque de nuevo; **Leer de nuevo las
   superficies** tras cambiar las superficies o los topes.
3. **Calor y presión**: *intercambiados con las columnas vecinas (3D)* o *cada columna por separado (multi-1D)*.
   **Procesos**: cuántos procesos hacen el trabajo que cada columna hace por sí sola (1, o *uno por núcleo*).
4. **Facies por polígono**: una fila por polígono — la capa, los vértices como `x y; x y; x y` en el sistema de
   coordenadas del proyecto, y la litología dentro.
5. **Mapas de facies**: una fila por capa — la malla de códigos y la leyenda `1: sandstone; 2: shale`.
6. **Condiciones de contorno a partir de mapas**: una fila por mapa — qué es, la edad (Ma) para la lámina de agua y el
   flujo de calor o el horizonte de una erosión (vacío para β), y la malla.
7. **Adoptar la calibración**: elija un modelo 1D calibrado; su factor de flujo de calor, su rift y sus factores de
   permeabilidad pasan a ser los del modelo 3D.
8. **Guardar y calcular**. El resumen da, sobre el bloque hoy, el rango de temperatura en el tope de cada capa y de la
   tasa de transformación de las rocas generadoras; luego, en cada pozo dentro del bloque, el desajuste de la columna
   más cercana frente a las mediciones guardadas en los modelos 1D del pozo (número, rms y sesgo de las temperaturas,
   %Ro, presiones y porosidades); y los avisos con el número de columnas en que valen.
9. En los dos paneles elija la **figura** — un mapa en un horizonte (elija el horizonte), el bloque, o un corte
   (oeste–este o sur–norte, y qué fila o columna) — y mueva el control de **edad**; **Guardar el gráfico…** lo graba
   en PDF, DXF, SVG o PNG. **Exportar el bloque (VTK)…** graba el bloque a la edad del panel de abajo; **Exportar los
   mapas hoy (CSV)…** graba, por columna, la profundidad, la temperatura, el %Ro y la sobrepresión de cada horizonte.

## Cómo funciona

* **La malla.** El rectángulo se divide en nx × ny columnas, la primera y la última en sus bordes. La profundidad de
  cada horizonte en cada columna se lee de su superficie de profundidad después de atarla a los topes de los pozos: los
  desajustes en los topes se krigan y se suman, de modo que el modelo respeta los topes y conserva la forma de la
  superficie entre los pozos (como en las superficies de *RockFace Tempo: el modelo de la tierra*). Un horizonte por
  encima del que está sobre él deja allí una capa de espesor nulo (un aviso).
* **Cada columna** es un modelo 1D: las capas con los espesores de la columna; la litología del primer polígono que
  contiene la columna, si no la del mapa de facies (el código del nodo más cercano), si no la de la propia capa; las
  erosiones con el espesor leído de su mapa (ninguna donde es cero); la lámina de agua y el flujo de calor leídos de
  sus mapas a cada edad (una tabla por columna), o la lámina de agua del modelo 1D escalada a la lámina de agua actual
  de la columna; el factor de estiramiento de un rift leído de su mapa. La compactación es vertical; todas las
  columnas comparten sus pasos de tiempo.
* **Calor y sobrepresión en 3D.** Cada paso de tiempo resuelve, de forma implícita y en un solo sistema, la
  conducción (y el flujo de compactación) de cada columna y entre las celdas de cada columna y de sus cuatro vecinas,
  este–oeste y norte–sur. Dos celdas intercambian por la parte de sus lados que se solapa en profundidad: por unidad
  de área de la columna, la conductancia es el solape × la media armónica de las dos conductividades (o k/μ para el
  agua) ÷ el cuadrado del espaciado en esa dirección — el flujo de dos puntos de los volúmenes finitos en columnas no
  alineadas en profundidad (Hantschel & Kauerauf 2009). Los lados del bloque están cerrados. Los espesores de sólidos
  de todas las columnas se corrigen juntos hasta que la corrida acoplada reproduce cada espesor actual a 1 m.
* **Madurez y generación** de la 2.3.0 y la 2.5.0 en cada columna, sobre las temperaturas 3D.
* **Varios núcleos.** La compactación, la generación y, en multi-1D, toda la corrida de cada columna son
  independientes; se reparten entre procesos, cada uno leyendo el archivo del proyecto. El calor y la presión
  acoplados son un sistema por paso de tiempo y corren en un proceso. La respuesta es la misma con uno o con varios.
* **Pozos y calibración.** La columna más cercana a un pozo lo representa. Las mediciones de los modelos 1D del pozo
  (temperaturas, reflectancias, presiones, porosidades) se comparan con esa columna a sus profundidades. *Adoptar la
  calibración* copia el factor de flujo de calor, el rift y los factores de permeabilidad del modelo 1D: las
  tendencias calibradas en 1D pasan a los modelos 2D y 3D.
* **El bloque en VTK.** Cada celda presente a la edad es un hexaedro (el cuadrado de la columna, su tope y su base, z
  hacia arriba en metros) con la capa, la temperatura, el %Ro, la sobrepresión, la porosidad y la tasa de
  transformación, en el formato VTK clásico que leen ParaView y otros visores 3D.

## Qué se verificó

* **La conducción 3D estacionaria** frente a la forma cerrada para un bloque calentado desde abajo por un flujo de
  calor que varía como un coseno en las dos direcciones (tope a temperatura fija, lados cerrados), en 24 × 16 columnas
  de 50 celdas: la parte lateral de la temperatura concuerda a 2,4·10⁻⁴ de su tamaño.
* **Columnas idénticas dan la respuesta 1D**: cuatro columnas iguales que intercambian calor y agua tienen las
  temperaturas de la corrida 1D a 10⁻¹⁰ °C y su sobrepresión a 0,001 MPa (los sólidos ajustados en la corrida
  acoplada).
* **Varios procesos dan la misma respuesta** que uno, valor por valor.
* **Los mapas llegan a las columnas**: en el bloque ILLUSTRATIVE la esquina noroeste tiene 450 m de Oligoceno
  erosionado y factor de estiramiento 2,2, la esquina sureste 150 m y 1,8; el Mioceno es lutita dentro del polígono del
  este; un mapa de facies y mapas de flujo de calor a dos edades dan a cada columna su litología y su tabla.
* **El intercambio suaviza los cambios laterales**: en el bloque ILLUSTRATIVE (36 columnas a 8 km) el mayor salto de
  temperatura entre columnas vecinas en el tope de la roca generadora es de 16,4 °C con cada columna por separado y de
  12,7 °C con el calor intercambiado; hoy allí la temperatura va de 80 a 132 °C y la tasa de transformación de 27 a
  94 %.
* **Los pozos**: en T1, a 5,7 km de la columna más cercana de esa malla, la columna frente a las mediciones
  ILLUSTRATIVE da rms de 4,1 °C, 0,05 %Ro, 2,1 MPa y 0,05 de porosidad.
* Todo el bloque ILLUSTRATIVE tarda unos 45 s en dos núcleos.

## Desde un script

```python
import rockface.api as rf


def main():
    prj = rf.create("basin.rockface")
    m = prj.tempo_example()                                # ILLUSTRATIVE
    b = prj.tempo_model3d_example()                        # 6 × 6 columnas
    b.set_block(workers=0)                                 # un proceso por núcleo
    bh = b.model3d()                                       # calor y sobrepresión intercambiados (3D)
    print(bh.horizon_map("Base Salt", "tr"))               # (ny, nx) hoy
    print(b.well_misfits())
    b.write_plot("tr.pdf", kind="map_tr", horizon="Base Salt", lang="es")
    b.write_plot("bloque.svg", kind="block_temperature", age=66, lang="es")
    b.write_plot("corte.png", kind="cut_ro", line="y", lang="es")
    b.write_vtk("bloque.vtk")
    n = prj.new_model3d("ILLUSTRATIVE area", box=[405000, 7605000, 435000, 7635000], spacing_m=5000, like=m)
    n.set_facies_polygons("Top Miocene", [{"polygon": [(425000, 7600000), (440000, 7600000), (440000, 7640000)],
                                           "lithology": "shale"}])
    n.set_maps(beta="Rift stretching factor (ILLUSTRATIVE)")
    n.adopt_calibration(m)


if __name__ == "__main__":                                  # necesario cuando se piden varios procesos
    main()
```

## Límites y problemas comunes

* Cada columna tarda alrededor de un segundo; un espaciado fino multiplica el tiempo (como máximo 2500 columnas). El
  calor y la presión acoplados corren en un proceso, así que más núcleos acortan solo parte de la corrida.
* Las columnas son verticales y quedan en sus posiciones del mapa; las fallas están presentes por los saltos de las
  superficies, no como cuerpos con propiedades propias (fallas que dejan o no pasar fluidos llegan con la migración,
  2.9.0); la sal que fluye y la restauración estructural llegan con los módulos especiales (2.10.0).
* La conductividad y la permeabilidad son iguales en todas las direcciones, y los lados del bloque están cerrados.
* La facies se da por capa, por polígono o mapa: una malla 3D de celdas con facies propia (un modelo geocelular)
  todavía no se lee.
* RockFace no tiene sísmica: los resultados se muestran con los pozos y los mapas del proyecto.
* Los resultados se calculan de nuevo cuando se piden, no se guardan en el proyecto; el bloque y los mapas se pueden
  exportar.
* La migración del petróleo expulsado llega en la 2.8.0–2.9.0.

## Cobertura

COVERAGE PMA7 (el modelo 3D a partir de mapas y los mapas de facies; propiedades de fallas con la migración), PMC8
(multi-1D y la simulación 3D completa), PMC10 (varios núcleos), PMJ4 (pozos extraídos, calibración pasada desde el
1D), PMJ3, PMJ5 y PMJ6 en parte — RockFace Tempo 2.7.0.
