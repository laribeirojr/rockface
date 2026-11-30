# RockFace Tempo: la historia de soterramiento

## Para qué sirve

La **historia de soterramiento** muestra a qué profundidad estuvo cada capa de un modelo 1D a lo largo del tiempo:
los sedimentos descompactados hasta el espesor que tenían cuando se depositaron, las secciones que la erosión quitó
después, el agua sobre el fondo marino y la subsidencia del basamento. Es la base de todo lo que sigue — temperatura y
madurez (2.3.0), presión (2.4.0), generación y expulsión (2.5.0). La pestaña **Historia de soterramiento** ofrece:

* la **paleobatimetría** y el **nivel del mar** del modelo a lo largo del tiempo, en tablas de edad y metros;
* la historia calculada a partir de la columna actual, con el **ajuste** de cada capa y el **soterramiento máximo** de
  cada horizonte;
* dos **gráficos lado a lado**, cada uno elegido por separado: el gráfico de soterramiento, la columna hoy, un
  horizonte en el tiempo y la subsidencia (total, tectónica y lámina de agua) — guardados en PDF, DXF, SVG o PNG;
* las profundidades de los horizontes a lo largo del tiempo en un archivo **CSV**.

## Antes de empezar

* Un modelo 1D con litología y edades de depósito en todas las capas, y sus erosiones e hiatos (*RockFace Tempo:
  litologías y el modelo de cuenca*) — o la **cuenca ILUSTRATIVA**, cuyo modelo en ILLUSTRATIVE-T1 ya tiene
  paleobatimetría desde 130 Ma hasta hoy.

## Paso a paso

1. Pestaña **Historia de soterramiento**: elija el **modelo**. La historia se calcula al instante con los ajustes
   guardados en él.
2. **Paleobatimetría**: una fila por edad en Ma con la lámina de agua en metros; **+** añade una fila y **−** quita la
   seleccionada. Entre dos filas la profundidad se interpola linealmente; antes de la más antigua y después de la más
   joven se mantiene constante. Con la tabla vacía, la lámina de agua de hoy vale para toda la historia.
3. **Nivel del mar**: la altura del mar sobre el nivel de hoy en cada edad (negativa cuando estaba más bajo). Con la
   tabla vacía se queda en el nivel de hoy.
4. **Paso de tiempo** (Ma) y **espesor de celda** (m): la historia se calcula en cada paso de tiempo y en todas las
   edades del modelo (inicio y fin de cada depósito y erosión); cada capa se corta en celdas de cerca de ese espesor.
   Las **densidades del manto** y **del agua** son las de la subsidencia tectónica.
5. **Guardar y calcular**. El resumen bajo el botón dice cuántas capas se ajustaron a su espesor actual y a qué
   profundidad máxima estuvo cada horizonte bajo la superficie del sedimento, y cuándo; aparece un aviso si la lámina
   de agua de hoy no coincide con la profundidad del fondo marino en el pozo.
6. Elija los **gráficos**: el primer panel empieza con el gráfico de soterramiento, el segundo con la columna hoy; el
   segundo puede quedar vacío. **Bajo la superficie del sedimento** dibuja el soterramiento en profundidad bajo el
   fondo marino en lugar de TVDSS; para un horizonte en el tiempo, elija el horizonte. **Guardar el gráfico…** escribe
   PDF, DXF, SVG o PNG.
7. **Exportar las profundidades (CSV)…** escribe una fila por paso de tiempo: la edad, el nivel del mar, la lámina de
   agua, el fondo marino, todos los horizontes en TVDSS y la subsidencia tectónica.

## Cómo funciona

* **Celdas de sólido constante.** Cada capa se corta en celdas; una celda guarda para siempre su espesor de *sólido* —
  los granos no se crean ni se pierden. Su espesor en cualquier momento es el sólido dividido por 1 − φ, con φ la
  porosidad que da la ley de la litología (Athy 1930, con los coeficientes de Sclater & Christie 1980) a la
  profundidad del centro de la celda bajo la superficie del sedimento.
* **Depósito y erosión.** Una capa se deposita de modo uniforme en sólido desde el inicio hasta el fin de su edad de
  depósito, la celda de abajo primero; una sección erosionada se deposita después de la capa que tiene debajo y se
  quita de arriba hacia abajo durante la erosión.
* **Compactación irreversible.** La porosidad sigue el soterramiento más profundo que tuvo la celda, no su
  profundidad actual: una roca levantada por la erosión guarda la porosidad de cuando estuvo más profunda (Hantschel &
  Kauerauf 2009, cap. 2 y 3).
* **El sólido se encuentra, no se da.** Lo que se conoce es el espesor actual de cada capa y el espesor de cada
  sección erosionada cuando empezó la erosión. La historia se corre hacia adelante y el sólido de cada capa se corrige
  por la razón entre el espesor buscado y el modelado hasta reproducir cada capa a 1 mm — la descompactación clásica
  de Sclater & Christie (1980) y Allen & Allen (2013), hecha hacia adelante para respetar la compactación irreversible
  y la erosión.
* **Profundidades.** TVDSS, metros bajo el nivel del mar de hoy, positivo hacia abajo: la superficie del sedimento
  está en la lámina de agua menos el nivel del mar de la época.
* **Subsidencia tectónica** (isostasia de Airy; Steckler & Watts 1978; Allen & Allen 2013, ec. 9.30): la profundidad
  que tendría el basamento solo bajo agua, Y = S·(ρm − ρb)/(ρm − ρw) + Wd − ΔSL·ρm/(ρm − ρw), con S el espesor de
  sedimento descompactado, ρb su densidad aparente media, Wd la lámina de agua y ΔSL el nivel del mar; ρm 3300 y
  ρw 1030 kg/m³ por defecto.

## Qué se comprobó

* **Descompactación frente a la integral en forma cerrada.** Una capa de lutita de 1000 m entre 1000 y 2000 m bajo el
  fondo marino guarda el sólido dado por la integral de 1 − φ0·e^(−c·z) en sus profundidades; depositada sola en la
  superficie, debe tener el espesor h0 con el mismo sólido, hallado de forma independiente por búsqueda de raíz: unos
  1300 m. La historia lo da al 0,2 %.
* **Irreversibilidad.** Bajo 600 m de una sección luego erosionada, la capa de abajo se compacta; quitada la sección,
  guarda su espesor y su porosidad hasta volver a estar más profunda; hoy tiene exactamente el espesor del pozo.
* **Conservación.** En todo momento el sólido de las celdas presentes es igual al sólido depositado y aún no
  erosionado.
* **Airy.** Con una roca que no se compacta (porosidad 30 %, densidad de grano 2650), la subsidencia tectónica es igual
  a la fórmula a mano hasta el micrómetro, y sin sedimento es la lámina de agua corregida por el nivel del mar.
* **La cuenca ILUSTRATIVA**: todas las capas reproducidas hoy a 1 mm; Top Oligocene 300 m bajo la superficie del
  sedimento a 20 Ma, bajo la sección erosionada entre 20 y 15 Ma, y en la superficie a 15 Ma.

## Desde un script

```python
m = prj.tempo_example()                      # ILUSTRATIVO
m.set_settings(pwd=[[0, 1800], [23, 1600], [66, 1200], [113, 50]], sea_level=[], dt_ma=0.5)
h = m.burial()
for f in h.fit:
    print(f["layer"], f["wanted_m"], f["model_m"])
print(h.max_burial("Top Salt"))              # (edad en Ma, metros bajo la superficie del sedimento)
print(h.depth_of("Top Albian")[h.at(66.0)])  # TVDSS a 66 Ma
m.write_plot("soterramiento.pdf", kind="burial", below_seafloor=True)
m.write_plot("subsidencia.svg", kind="subsidence", lang="es")
m.write_burial_csv("soterramiento.csv")
```

## Límites y problemas comunes

* La historia es la de un punto (1D); el soterramiento a lo largo de una sección llega en la 2.6.0 y sobre mapas en la
  2.7.0.
* La compactación depende solo de la profundidad (compactación mecánica por la ley de porosidad); la compactación por
  la tensión efectiva y la sobrepresión llegan con la presión en la 2.4.0, y la compactación química después.
* Una capa sin litología o sin edades detiene el cálculo y se nombra en el resumen; una fila mala en una tabla (una
  letra, una edad negativa) se avisa, no se guarda.
* Las edades del modelo siempre se calculan, sea cual sea el paso de tiempo; un paso menor dibuja curvas más suaves
  entre ellas y sigue más de cerca el soterramiento máximo, por eso cambia poco el resultado.

## Cobertura

COVERAGE PMA8 (paleobatimetría y nivel del mar a lo largo del tiempo), PMC1 (descompactación e historia de
soterramiento), PMC2 (subsidencia tectónica), PMJ1 (gráficos de soterramiento, profundidad y tiempo), PMJ2 (el visor
1D con sus entradas y dos gráficos lado a lado) — RockFace Tempo 2.2.0.
