# RockFace Terra: diseñador de perfiles

## Para qué sirve

El perfil de sondeo de un pozo tiene un formato fijo. A veces un perfil debe mostrar otra cosa: curvas geofísicas
junto a la litología, un ensayo químico en barras, un perfil granulométrico, muestras como símbolos, zonas de una
clasificación. El **diseñador de perfiles** compone un perfil libremente a partir de las tablas de la obra. Usted
elige las columnas, lado a lado, bajo un encabezado y sobre un pie, y el diseño se dibuja para cualquier sondeo,
página por página.

## Antes de empezar

* Los datos están en **Terra → Tablas** (vea *Tablas de datos*). La litología y las descripciones también pueden
  venir directamente de las capas de los sondeos.
* Abra el diseñador en **Tablas → Diseñador de perfiles…**. La primera vez ofrece un diseño estándar para empezar:
  * el encabezado: la obra, el sondeo y sus coordenadas;
  * la profundidad;
  * la litología, con los colores y tramas de los suelos y la sangría granulométrica;
  * las descripciones;
  * las curvas de la primera tabla de profundidad;
  * una leyenda y una barra de escala.

## Paso a paso

1. Pestaña **Página y profundidades**:
   * la página: A4, A3, Carta, Legal o cualquier tamaño, vertical u horizontal, con sus márgenes;
   * el **rango de profundidad**: de los datos, del collar o escrito;
   * la **escala** 1:N;
   * hacia abajo en la página, la profundidad medida o la **profundidad vertical verdadera**. Un sondeo desviado
     sigue su levantamiento.
   * el encabezado en todas las páginas o solo en la primera, y el pie en todas o solo en la última;
   * **una hoja continua** en lugar de páginas.
2. Pestaña **Columnas**: **Añadir una columna** de uno de diez tipos. **Subir** y **Bajar** cambian el orden, y cada
   columna tiene su ancho (o una x fija) y título.
   * **Profundidad**: profundidad medida, cota o TVD, marcas mayores y menores.
   * **Curvas**: varias por columna, con líneas y símbolos, escala lineal o logarítmica y vuelta. Se pueden rellenar
     a la izquierda, a la derecha, hasta un valor o entre dos curvas, con un segundo color donde las curvas se
     cruzan.
   * **Litología**: colores y tramas de un esquema. La **sangría** dibuja un perfil granulométrico, por porcentaje,
     por palabra clave (un esquema de sangría) o por un valor en una escala. Contactos y etiquetas son opcionales.
   * **Texto**: las descripciones de los intervalos, con ajuste de línea. Varias columnas se pueden unir con un
     separador, con sus títulos si se quiere.
   * **Notas en profundidades**: textos con línea guía.
   * **Barra de zonas**: bandas con etiquetas, coloreadas por un esquema de palabra clave o de rangos.
   * **Barras**: dibujadas desde un valor base. Con **polaridad**, los valores positivos van a un lado del cero y los
     negativos al otro, en dos colores.
   * **Porcentajes**: varias columnas apiladas hasta el 100 %.
   * **Puntos** y **puntos por clases**: símbolos en profundidades con etiquetas, y clases por rangos de valor.
3. **Esquemas…** vinculan valores con rellenos, tramas, líneas, símbolos y etiquetas. Cuatro tipos:
   * **palabra clave**: coincide con el valor entero o con parte de él, distinguiendo mayúsculas o no;
   * **rango**: desde–hasta;
   * **litología**;
   * **sangría**.

   Haga uno **de una columna** de una tabla, que usa sus valores distintos o clases iguales. O haga uno **de los
   suelos**, el catálogo de la obra con sus colores y tramas.
4. Pestaña **Dibujo**: añada los objetos de dibujo:
   * texto;
   * líneas, polilíneas, polígonos, rectángulos (con esquinas redondeadas), elipses;
   * discordancias (una línea ondulada);
   * imágenes;
   * la **leyenda** de un esquema;
   * una **barra de escala**.

   Ponga cada objeto en el encabezado, en el pie o en el perfil, donde se puede anclar a una profundidad. Los puntos
   van en milímetros. El **texto** se puede vincular a los datos con `{hole_id}`, `{easting}`, `{northing}`,
   `{elevation}`, `{site}`, `{company}`, `{page}`, `{pages}` y `{scale}`, o con una columna de una tabla de collares
   o de datos del proyecto, como `{settings:Driller}`. **Organizar** los objetos seleccionados: alinearlos, darles el
   mismo tamaño, espaciarlos por igual, o traerlos al frente o enviarlos al fondo.
5. Elija el **sondeo** arriba. Pase las páginas con ◀ ▶. **Exportar** a PDF, DXF, Word, DWG o PNG.

## Cómo funciona

* La profundidad baja por la página a la escala: 1:100 pone 10 mm por metro. Con la profundidad vertical verdadera,
  cada profundidad pasa antes por la trayectoria del sondeo.
* El valor de una curva va a lo ancho de la columna entre el mínimo y el máximo (de los datos, si están vacíos). La
  escala logarítmica sirve para resistividades. Con la vuelta, un valor más allá del máximo vuelve por la izquierda
  en lugar de cortarse.
* Una sangría de litología del 55 % dibuja el intervalo en el 55 % del ancho de la columna. Las sangrías
  granulométricas estándar son:

  | Arcilla | Limo | Arena | Grava | Bolos | Roca |
  |---|---|---|---|---|---|
  | 20 % | 35 % | 55 % | 75 % | 95 % | 100 % |
* Una página lleva las profundidades que caben en el espacio bajo su encabezado, la banda de títulos y el pie. La
  página siguiente empieza donde terminó la anterior.

## Desde un script

```python
s = prj.terra_example()
d = s.new_design("Perfil gamma", starter=True)              # encabezado, profundidad, litología, descripciones
d["columns"].append(rf.terra_designer.new_column("bar", table="Logs", column="SP", polarity=True))
s.save_design(d)
s.scheme_from_soils()
s.write_design("Perfil gamma", "SP-01", "SP-01.pdf")
```

## Límites y problemas comunes

* Una columna sin datos para el sondeo elegido sale vacía, solo con su marco y su título.
* Las tramas son las de RockFace: arena, limo, arcilla, grava, bolos, orgánico, turba, relleno, roca y un rayado
  diagonal.
* Los colores de líneas y símbolos van al PDF y a las imágenes. El DXF los conserva por capa.
* Las columnas de **imágenes**, **perfiles escaneados (raster)**, **renacuajos**, **gráfico cruzado** y **función**,
  las plantillas aplicadas a muchos sondeos, varios sondeos lado a lado y todos los sondeos a la vez llegan en
  RockFace Terra 1.18.0.

## Cobertura

COVERAGE ST6, ST7, ST8, ST9, ST10, ST11, ST12, ST13, ST14 — RockFace Terra 1.17.0.
