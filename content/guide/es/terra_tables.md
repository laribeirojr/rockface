# RockFace Terra: tablas de datos

## Para qué sirve

Los perfiles, mapas y secciones se dibujan a partir de datos. A menudo los datos llegan como hojas de cálculo,
archivos de texto, archivos LAS de una empresa de perfilaje o la base de datos de un laboratorio. La pestaña
**Tablas** guarda esos datos en la obra como tablas de cualquier número de sondeos, distinguidos por el **ID del
sondeo**:

* **Collares**: ID del sondeo, este, norte, cota, profundidades inicial y final, y la inclinación y el azimut de un
  sondeo recto inclinado.
* **Profundidad**: valores en profundidades (humedad, un perfil de rayos gamma, la resistencia de un cono).
* **Intervalo**: valores desde–hasta (un ensayo químico, una unidad geotécnica).
* **Litología**: una palabra clave desde–hasta, su descripción y la **sangría** de un perfil granulométrico (un
  porcentaje, una palabra clave o un valor en una escala).
* **Levantamiento**: profundidad, inclinación (o buzamiento) y azimut de un sondeo desviado, para calcular su
  profundidad vertical verdadera.
* **Textos**: notas en profundidades. **Construcción de pozo**: elementos desde–hasta con sus diámetros exterior e
  interior. **Rango**: filas de píxeles de un perfil escaneado contra profundidades. **Datos del proyecto**: nombre,
  empresa, ubicación, responsable, fecha de perforación, comentarios.

Cada tipo tiene sus **columnas obligatorias** (marcadas con \*), que no se pueden renombrar ni eliminar. Cada tabla
admite cualquier número de columnas propias, cada una con nombre, descripción y unidad.

## Antes de empezar

* Elija la obra arriba en la ventana de Terra.
* Los archivos de Excel, OpenDocument y Access no necesitan nada más. Un servidor de base de datos necesita su
  controlador (para ODBC, `pyodbc`).

## Paso a paso

1. **Abrir…** un archivo: texto (CSV, TXT, DAT, PRN), libro (XLSX, XLS, ODS), archivo LAS (1.2, 2.0 o 3.0) o base
   de datos (Access, SQLite). Elija el **tipo de tabla**. Después ajuste las opciones:
   * texto: el delimitador, el calificador de texto, la fila de los títulos, las filas a omitir, el símbolo
     decimal, anchos fijos, la codificación;
   * libro: la hoja;
   * base de datos: la tabla, o una consulta en SQL;
   * archivo LAS: profundidades en pies convertidas a metros. El nombre del pozo pasa a ser el ID del sondeo.
2. Revise la **asignación**: cada columna de la tabla y la columna del origen de donde viene. Los nombres que
   coinciden (en inglés, portugués o español) se asignan solos. **Crear las demás columnas del origen** conserva el
   resto. La vista previa muestra las primeras filas.
3. **Abrir varios…** abre muchos archivos a la vez, por ejemplo un LAS por sondeo en una sola tabla de
   profundidad. Con una tabla seleccionada, **Abrir…** también puede añadirle las filas de un archivo.
4. Edite en la cuadrícula. Escriba en una celda. Escribir en la última fila añade una fila. **Ctrl+V** pega celdas
   copiadas de una hoja de cálculo. Doble clic en el título de una columna para nombre, descripción y unidad. Los
   menús **Filas** y **Columnas** insertan, eliminan y vacían.
5. Menú **Datos**:
   * **Ordenar** por hasta tres columnas;
   * **Transformar**: una fórmula de las columnas, por ejemplo `to - {from}`, `if(N >= 10, 1, 0)`, `log10(C5)`;
   * **Estadística** de las columnas seleccionadas: media, mediana, cuartiles, desviación estándar de la muestra o
     de la población, intervalo de confianza de la media, asimetría, curtosis y una prueba de normalidad. Se puede
     excluir un valor nulo;
   * **Transponer**;
   * **Recargar del origen**.

   **Buscar y reemplazar** admite `*` y `?`.
6. **Convertir** una tabla de profundidad en tabla de intervalos (cada valor hasta la profundidad siguiente), una
   tabla de intervalos en tabla de litología, texto en números y números en texto (con ceros a la izquierda).
7. **Sondeos**:
   * **Escribir en los sondeos** convierte una tabla de collares en los sondeos de la obra (los nuevos se crean,
     los demás se mueven), una tabla de litología en sus capas y una tabla de levantamiento en sus levantamientos;
   * **De los sondeos** hace esas tablas a partir de la obra;
   * los ID de los sondeos se pueden renombrar, dar a las filas vacías o quitar;
   * **Inclinación ⇄ buzamiento** define cómo se leen los ángulos de un levantamiento.
8. **TVD**:
   * **Crear TVD, X, Y, Z** añade la profundidad vertical verdadera y la posición de cada fila;
   * **Exportar XYZ** escribe el ID del sondeo, X, Y y Z de cada fila, para programas de mallas o 3-D.

   Los dos usan uno de cinco métodos: mínima curvatura, radio de curvatura, tangencial balanceado, ángulo medio o
   tangencial.
9. **Exportar** la tabla (CSV, TXT, DAT con su delimitador y símbolo decimal, XLSX, SYLK, BLN, BNA), o **todas las
   tablas en un libro**, una por hoja.

## Cómo funciona

* Un sondeo con levantamiento se dibuja a lo largo de él. Donde Terra necesita la cota de una profundidad
  (perfiles, secciones, el modelo 3-D), sale de la trayectoria del sondeo. Un sondeo sin levantamiento sigue recto
  en su inclinación, como antes.
* La **mínima curvatura** une las estaciones con arcos de círculo. El **radio de curvatura** hace variar por igual
  la inclinación y el azimut. El **tangencial balanceado** y el **ángulo medio** promedian las direcciones de las dos
  estaciones. El **tangencial** toma la dirección de la estación inferior y es el más burdo.
* Una profundidad entre dos estaciones queda en el mismo arco o recta que las estaciones. Así, una muestra entre
  ellas se ubica de forma coherente.
* La estadística prueba la normalidad por Kolmogorov–Smirnov, con el valor crítico de Lilliefors. Ese valor es el
  correcto cuando la media y la desviación salen de los propios datos.

## Desde un script

```python
s = prj.terra_example()
t = s.open_table("logs/SP-01.las", "depth")                 # LAS 1.2, 2.0 o 3.0
s.import_into_table(t.name, "logs/SP-02.las")
s.new_table("survey", "Levantamiento", rows=[["SP-03", 0, 0, 0], ["SP-03", 20, 12, 135]])
s.apply_table("Levantamiento")                              # el SP-03 ahora sigue su levantamiento
s.positions("SP-03", [10, 20], method="minimum_curvature")
s.transform_table(t.name, "GR_API", "GR * 1.0")
s.table_statistics(t.name, "GR", exclude=-999.25)
s.write_xyz(t.name, "perfiles_xyz.csv")
rf.terra_tables.read_las("a.las")["rows"]
```

## Límites y problemas comunes

* Una tabla pertenece a una obra. Para usarla en otra, expórtela y ábrala allí.
* Escribir una tabla de litología en los sondeos reemplaza sus capas. Haga antes una tabla **De los sondeos** para
  guardar una copia.
* Las fechas se guardan como texto.
* La profundidad de un archivo LAS se convierte de pies cuando su unidad lo indica (F, FT). Las demás curvas
  conservan sus unidades.
* Las tablas muy grandes (cientos de miles de filas) conviene guardarlas en una base de datos y leerlas con una
  consulta.

## Cobertura

COVERAGE ST1, ST2, ST3, ST4, ST5 — RockFace Terra 1.16.0.
