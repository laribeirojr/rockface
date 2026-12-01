# RockFace Tempo: la vista 3D interactiva, los resultados sobre la sísmica y modelos geocelulares

## Para qué sirve

Los resultados de un modelo de cuenca se leen junto con lo que el proyecto ya tiene. RockFace Tempo:

* gira un **modelo 3D en una vista interactiva** — a cualquier edad, desde cualquier dirección, cortado por rebanadas,
  coloreado por capa o por un resultado;
* dibuja los resultados de una sección sobre su **sísmica** (un archivo SEG-Y): los horizontes del modelo, los
  contornos de temperatura, reflectancia, sobrepresión o transformación, y los pozos cerca de la línea;
* lleva un **modelo geocelular** (una malla de puntos de esquina con sus facies y propiedades, como la escriben los
  programas de modelado de reservorios) a un modelo 3D, para que el modelo directo se ejecute con sus facies.

## Antes de empezar

* Un **modelo 3D** para la vista y la malla geocelular, una **sección** (o un corte de un modelo 3D) para la sísmica
  (*el modelo 2D en una sección*, *el modelo 3D a partir de mapas*).
* Un archivo SEG-Y: en profundidad (m), o en tiempo doble (ms) con una tabla tiempo–profundidad.
* Un archivo GRDECL (SPECGRID, COORD, ZCORN, ACTNUM y propiedades como FACIES, PORO, NTG) en las coordenadas y
  profundidades del proyecto.

## Paso a paso

1. Pestaña **Modelo 3D**, **Guardar y calcular** (o la historia ya calculada), luego **Vista 3D interactiva…**:
   arrastre sobre el bloque para girarlo, la rueda para ampliar; a la derecha la magnitud, el paso de tiempo, la
   exageración vertical (automática o escrita) y las cuatro rebanadas (oeste, este, sur, norte) que cortan el bloque
   para mostrar su interior; **Restablecer la vista**; **Guardar el gráfico…** escribe la vista en PDF, SVG o PNG.
2. Pestaña **Sección (2D)**, **Sobre la sísmica…**: el archivo SEG-Y, su eje vertical (profundidad, o tiempo con la
   tabla como `0 1800; 2000 3500; 4000 7000` — pares de milisegundos y metros), el resultado cuyos contornos se
   dibujan; **Mostrar**. **Guardarla con la sección** guarda el lugar del archivo y el eje en el modelo. En la pestaña
   del modelo 3D, **Corte sobre la sísmica…** hace lo mismo a lo largo del corte del gráfico de abajo.
3. Pestaña **Modelo 3D**, **Modelo geocelular…**: la malla; **Leer la malla** lista su tamaño, las celdas activas y
   las propiedades; la propiedad de facies y, con **+**, la litología de cada código de facies (los códigos no
   listados mantienen la litología de la capa); las propiedades que guardar como mapas (`PORO, NTG`); opcionalmente la
   relación neto/bruto y la porosidad del carrier a partir de NTG y PORO; **Llevarlo al modelo**. Calcule el modelo de
   nuevo para usarlas.

## Cómo funciona

* **Vista 3D.** Una proyección ortográfica con el azimut del observador (0° desde el sur, en sentido horario) y la
  elevación; solo se dibujan las caras vueltas hacia el observador, de la más lejana a la más cercana (el algoritmo del
  pintor: Newell, Newell & Sancha 1972). Las rebanadas mantienen un rango de columnas en x y en y, y las caras cortadas
  muestran el interior.
* **SEG-Y.** RockFace lee y escribe los archivos con código propio según el estándar de la SEG (SEG Y rev 1, 2002): el
  encabezado textual (EBCDIC o ASCII), el encabezado binario (intervalo de muestreo, muestras por traza, formato de las
  muestras: punto flotante IBM o IEEE, enteros de 4, 2 o 1 byte), y de cada encabezado de traza el escalar de las
  coordenadas, la posición del CDP (o la de la fuente), los números de inline y crossline y el retardo. Las trazas
  cercanas a la línea (a menos de dos veces su espaciado, al menos 100 m) se colocan a su distancia a lo largo de ella;
  una sección en tiempo se convierte a profundidad con la tabla (extendida en los extremos con la velocidad del último
  intervalo).
* **Contornos.** En cada columna de la sección, la profundidad en la que el resultado de hoy cruza cada nivel; los
  horizontes son los del modelo hoy.
* **Sísmica ILUSTRATIVA.** `example_seismic` (desde un script) escribe una sección sintética en profundidad del propio
  modelo: la impedancia acústica de cada capa por su litología y porosidad (Gassmann sobre el armazón de porosidad
  crítica, como en la geomecánica), interpolada entre las columnas, los coeficientes de reflexión (Z2 − Z1)/(Z2 + Z1)
  convolucionados con una ondícula de Ricker de 120 m (Ricker 1953). Es un sismograma sintético, no una línea
  registrada.
* **Mallas geocelulares.** El arreglo de puntos de esquina del OPM Flow Reference Manual (2023): los pilares de COORD,
  las ocho profundidades de esquina de ZCORN, un valor por celda en las propiedades (repeticiones como `n*v`). En cada
  columna del modelo 3D se toma la columna de celdas activas más cercana; en cada capa, las celdas cuyo centro queda
  entre su tope y su base dan la facies (el código más frecuente) y cada propiedad (la media). Las facies se vuelven un
  mapa de facies de la capa — una malla de códigos con la litología de cada uno — y las propiedades se vuelven mallas
  del proyecto.

## Qué se verificó

* **Vista 3D**: los ejes de la pantalla son ortonormales; desde el sur solo se dibuja la cara sur de los lados (este y
  oeste quedan de canto, el norte queda detrás), toda celda del tope aparece vista desde arriba, las caras vienen de la
  más lejana a la más cercana, y rebanadas de 3 × 4 columnas dejan 12 celdas de tope y caras cortadas.
* **SEG-Y**: el número IBM del ejemplo clásico, C276A000 en hexadecimal, es −118,625 en los dos sentidos; archivos IEEE
  e IBM escritos y leídos de vuelta dan las trazas, las coordenadas (con escalar −100), el intervalo de muestreo, el
  retardo y el encabezado textual; las trazas se colocan a su distancia a lo largo de una línea y una traza fuera de
  ella queda fuera; una tabla tiempo–profundidad de 2000 m/s convierte las muestras exactamente.
* **Sísmica ILUSTRATIVA**: en la sección ILUSTRATIVA la reflexión más fuerte cerca del Top Salt (halita contra creta)
  queda a menos de 12 m del horizonte del modelo en trazas del inicio, del medio y del final de la línea; el contorno
  de 80 °C queda donde la temperatura de la columna es 80 °C (dentro de 0,5 °C).
* **Mallas geocelulares**: una columna de dos celdas sobre pilares inclinados da los centros de la geometría de puntos
  de esquina, la celda inactiva y el valor por defecto (`1*`); una malla escrita y leída de vuelta es la misma; una
  malla con COORD corto se rechaza. Sobre el modelo 3D ILUSTRATIVO, una malla con lutita (código 2) al este del centro
  en el Mioceno vuelve lutita el Mioceno exactamente en las columnas al este del centro y deja las otras como estaban;
  PORO y NTG se vuelven mallas, y el carrier toma la relación neto/bruto y la porosidad medias.

## Desde un script

```python
b = prj.tempo_model3d_example()                            # ILUSTRATIVO
b.view3d_plot("bloque.pdf", key="temperature", az=140, el=28, slices=(0, 3, 1, None))
g = b.example_geocellular("modelo.grdecl", codes={"Top Miocene": (2, 420000.0)})
a = b.geocellular(g, legend={2: "shale"}, props=("PORO",), carrier=True)
print(a.facies_maps, a.carrier)
s = prj.tempo_section_example()
f = s.example_seismic("linea.sgy")
s.set_seismic(str(f), "depth")
v = s.seismic_view(key="ro")
s.special_plot(v, "sobre_sismica.pdf", "seismic_section")
seis = prj.read_segy(f, "depth")
print(seis.summary())
```

## Límites y problemas comunes

* La vista 3D dibuja las caras externas y cortadas del bloque con colores planos; sirve para mirar y guardar imágenes,
  no para interpretar dentro del programa. Para renderizado de volumen, el VTK del bloque va a ParaView.
* RockFace no interpreta sísmica: los horizontes son los del modelo. Una línea SEG-Y debe estar en las coordenadas del
  proyecto; las trazas a más de dos veces su espaciado de la línea no aparecen. Una sección en tiempo necesita una
  tabla tiempo–profundidad.
* La malla geocelular se muestrea en las columnas y capas del modelo (el modelo no toma sus celdas una a una); una capa
  solo recibe un mapa de facies donde aparece un código de la leyenda. La malla debe estar en las coordenadas y las
  profundidades TVDSS del proyecto; los MAPAXES girados no se aplican.

## Cobertura

COVERAGE PMJ3 (visores 2D y 3D con superposiciones en el tiempo: la vista 3D interactiva), PMJ5 (resultados mostrados
con la sísmica y los datos de pozo) y PMJ6 (modelos geocelulares llevados al modelado directo) — RockFace Tempo 2.11.0.
