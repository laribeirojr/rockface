# RockFace Terra: pozos de monitoreo, niveles de agua y el mapa potenciométrico

## Para qué sirve

Registrar cómo se construyó un **pozo de monitoreo**, **piezómetro**, **pozo de vapor** o **pozo de abastecimiento**,
verificar la construcción con el sondeo y sus niveles de agua, dibujar el **perfil constructivo** junto a las capas del
sondeo (PDF y DXF) y hacer el **informe** del pozo con el mapa de ubicación y las fotografías. Con las lecturas de
todas las campañas, ver los **niveles de agua** en una tabla y en **hidrogramas**, y dibujar el **mapa
potenciométrico** de una campaña — las líneas equipotenciales y la dirección del flujo — en PDF (A4 o A3) o en DXF con
coordenadas UTM.

## Antes de empezar

Una obra con pozos (tipo PM, PZ, PMV o PP) y sus capas. Para los niveles y el mapa, lecturas de nivel de agua con
**campaña** (pestaña Sondeo o importación AGS/CSV); el mapa necesita al menos tres pozos leídos en la campaña.

## Paso a paso

1. Elija el pozo en la lista y abra la pestaña **Pozos → Construcción**.
2. Complete los diámetros de la perforación y del tubo, la ranura, el grano del prefiltro, la altura sobre el terreno,
   la profundidad del sello superficial y el método de perforación.
3. En la tabla, indique el techo y la base (m bajo el terreno) de cada parte construida: tubo liso (un techo negativo
   es la parte sobre el terreno), filtro, decantador, prefiltro, bentonita, lechada, la punta de muestreo de un pozo de
   vapor, un prefiltro fino o una arena de transición. Deje la fila vacía cuando la parte no existe.
4. **Guardar**. El cuadro de abajo lista las verificaciones; el dibujo de la derecha se rehace.
5. **Dibujo (PDF)…** o **Dibujo (DXF)…** escribe el perfil constructivo; **Fotografías…** guarda fotos del pozo;
   **Informe (PDF)…** escribe el dibujo y una hoja con el mapa de ubicación, las coordenadas, las verificaciones y hasta
   cuatro fotografías.
6. **Niveles de agua**: una fila por pozo, una columna por campaña con la carga (m) y, entre paréntesis, la
   profundidad del agua bajo el terreno. **Hidrogramas (PDF)…** dibuja las cargas en el tiempo con la tabla.
7. **Mapa potenciométrico**: elija la campaña, la equidistancia (vacía para automática), la interpolación y el papel, y
   pulse **Dibujar**; **Mapa (PDF)…** o **Mapa (DXF)…** escribe el mapa. El **Kriging** (1.22.0) ajusta un
   variograma a las cargas, con tendencia lineal donde la muestran, y **Mostrar → El mapa de error** dibuja la
   desviación estándar del kriging en lugar de las cargas (vea *RockFace Terra: el modelo 3D con incertidumbre*).

## Opciones

| Campo | Qué cambia |
|---|---|
| Equidistancia | El espaciado de las líneas equipotenciales (m de carga); vacía: unas ocho líneas en el rango, redondeada a 1, 2, 2,5 o 5 × 10ⁿ |
| Interpolación | Lineal en los triángulos entre los pozos, o distancia inversa (potencia 2); ambas solo dentro de la envolvente de los pozos |
| Papel | A4 o A3 apaisado |

## Cómo funciona

* **Verificaciones**: el filtro dentro del sondeo y alcanzando los niveles leídos (en un pozo de monitoreo), el
  prefiltro alrededor de todo el filtro, la bentonita sobre el prefiltro sin superponerse, el sello superficial, el
  decantador debajo del filtro, el tubo más estrecho que la perforación, la punta de un pozo de vapor. Un tubo distinto
  de 50 mm o una ranura distinta de 0,50 mm se muestra como información: la NBR 15495-1 (2007) indica ese material
  estándar, pero el dibujo sigue lo construido.
* **Dibujo**: el marco, el encabezado, la escala de profundidad y las capas del registro de sondeo, con el pozo a
  escala en la columna central (parte sobre el terreno, sello, lechada, bentonita, prefiltro, tubo, filtro ranurado,
  decantador) y los niveles de agua de las campañas. El DXF guarda cada elemento en su capa (WELL, WELL_FILL, SCREEN,
  WATER…).
* **Carga** = cota del terreno − profundidad del agua bajo el terreno; una lectura desde la boca del tubo se convierte
  en profundidad bajo el terreno con la altura del tubo.
* **Mapa**: las cargas se interpolan en una malla de 120 × 120; las líneas salen de la malla (marching squares) y se
  cortan donde saldrían de la envolvente de los pozos; las flechas apuntan en el sentido del gradiente (−∇h). El DXF
  está en los metros UTM de la obra y se superpone al plano.

## Desde un script

```python
s = prj.terra_site("ILLUSTRATIVE Terra site 11")
s.set_well_construction("PM-03", screen={"top_m": 0.8, "bottom_m": 5.5}, slot_mm=0.5)
print(s.well_checks("PM-03"))
s.well_drawing("PM-03", "PM-03.dxf"); s.well_report("PM-03", "PM-03.pdf")
tab = s.monitoring(); s.hydrographs("niveles.pdf")
pm = s.potentiometric(tab["campaigns"][0], interval=0.5)
s.potentiometric_map(tab["campaigns"][0], "mapa.pdf", paper="A3"); s.potentiometric_map(tab["campaigns"][0], "mapa.dxf")
```

## Límites y problemas comunes

* "Un mapa potenciométrico necesita al menos tres pozos leídos en la campaña": lea más pozos o elija otra campaña.
* El mapa no extrapola: fuera de la envolvente de los pozos no hay líneas. Ponga pozos en los bordes del área.
* Un pozo surgente (artesiano) leído sin presión no tiene carga y queda fuera del mapa.
* Pozos con filtro en acuíferos distintos no deben ir en el mismo mapa: elija los pozos por tipo (PM, PZ) y campaña.

## Cobertura

COVERAGE E23 (construcción de pozos de monitoreo y piezómetros), E24 (pozos de vapor), E25 (el perfil constructivo,
PDF y DXF), E26 (el informe del pozo con fotografías y mapa de ubicación), GL3 (niveles de agua por campaña,
hidrogramas y el mapa potenciométrico) — RockFace Terra 1.8.0.
