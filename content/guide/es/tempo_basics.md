# RockFace Tempo: el modelo de la tierra, los pozos y la estratigrafía

## Para qué sirve

**RockFace Tempo** modela la historia de una cuenca sedimentaria: cómo se soterraron, calentaron y presurizaron sus
capas, y cuándo sus rocas generadoras generaron petróleo y gas. Trabaja sobre el **modelo de la tierra** del proyecto
— un modelo único del subsuelo que comparten Tempo y las aplicaciones que vengan después:

* el **sistema de coordenadas** del proyecto (un código EPSG);
* los **pozos** del proyecto con su posición, referencia (*datum*), lámina de agua y profundidad final, y los
  **pseudopozos** (puntos de interés sin datos);
* el **marco estratigráfico**: los horizontes con su **edad** y su tipo (concordante, discordancia, basamento), cada
  uno situado en la carta cronoestratigráfica internacional;
* los **topes de pozo**, cada uno con su profundidad medida, su profundidad bajo el nivel del mar (TVDSS) y su
  posición a lo largo de la trayectoria del pozo.

Esta versión (2.1.0) construye el modelo. La historia de soterramiento llega en la 2.2.0, la temperatura y la
madurez en la 2.3.0, la presión en la 2.4.0 y la generación en la 2.5.0.

## Antes de empezar

* Un proyecto (Archivo → Nuevo proyecto en Petro, o cualquier archivo `.rockface`). Abra Tempo desde Petro (Inicio →
  Tempo, Ctrl+Shift+B), desde la ventana de bienvenida o solo (`rockface tempo proyecto.rockface`).
* Para aprender, use **Cuenca ILUSTRATIVA** en la barra de herramientas de Tempo: una cuenca sintética de verdad
  conocida, de 40 × 40 km, con seis pozos (uno desviado), ocho horizontes del fondo marino al basamento, sus topes,
  mapas de profundidad interpretados y un modelo 1D. Todos sus nombres llevan la palabra ILLUSTRATIVE; no es una
  cuenca real.

## Paso a paso

1. Pestaña **Estratigrafía**: escriba el código **EPSG** del sistema de coordenadas del proyecto y pulse
   **Definir**; su nombre aparece al lado. Cambiarlo después no convierte las posiciones ya guardadas — el programa
   pregunta antes.
2. **Nuevo horizonte…** añade un horizonte. En la tabla, escriba su **edad** en Ma, elija su **tipo** y su color y
   pulse **Guardar los horizontes**. La última columna muestra la unidad de la escala de tiempo a esa edad (por
   ejemplo, *Cretácico Inferior (Cretácico)*).
3. **Ordenar por edad** pone los horizontes del más joven al más antiguo; **Verificar** lista lo que preguntaría un
   revisor: un horizonte sin edad, uno más joven que el horizonte de encima, dos basamentos.
4. Pestaña **Pozos y topes**: los pozos del proyecto. Escriba su posición (x, y en el sistema del proyecto), la
   **referencia** (altura de la referencia de profundidad sobre el nivel del mar), la **lámina de agua** y la
   **profundidad final**, y pulse **Guardar los pozos**. **Nuevo pseudopozo…** pide un nombre y una posición.
5. Elija un pozo: sus topes aparecen con MD, TVDSS, x e y. Elija un horizonte, escriba la **MD** y pulse **Añadir o
   cambiar**; **Borrar el tope** quita el seleccionado.
6. **Importar topes (CSV)…** lee una tabla con las columnas *pozo*, *horizonte* y *MD* (encabezados en español,
   inglés o portugués); los pozos que no están en el registro se pueden crear. **Exportar topes (CSV)…** los guarda
   todos.

## Cómo funciona

* **Profundidades.** Las profundidades medidas (MD) van a lo largo del pozo desde su referencia. La TVDSS
  (profundidad vertical bajo el nivel del mar, positiva hacia abajo) es la profundidad por la trayectoria del pozo
  (curvatura mínima, como en la trayectoria de pozo) menos la altura de la referencia. En un pozo vertical sin
  trayectoria, TVDSS = MD − referencia.
* **Escala de tiempo.** Las edades vienen de la *Carta Cronoestratigráfica Internacional* de la Comisión
  Internacional de Estratigrafía (v2024/12): eones, eras, períodos y las épocas del Cenozoico, con sus nombres en los
  tres idiomas. Un proyecto puede guardar su propia tabla de unidades (por script). Los colores de las unidades son
  aproximaciones para la pantalla, no los códigos oficiales de la carta.
* **Unidades.** Por dentro, todo es SI (metros, segundos, kelvin, pascales); edades en Ma, tiempos en milisegundos de
  tiempo doble.

## Qué se comprobó

* Las edades de la carta (las bases de los períodos y de las épocas del Cenozoico) con la carta publicada v2024/12.
* En la cuenca ILUSTRATIVA, la TVDSS de cada tope del pozo desviado con la profundidad analítica del horizonte en la
  posición del tope (dentro del ruido de ±2 m añadido a propósito).
* Los topes escritos en CSV y leídos de nuevo salen iguales.

## Desde un script

```python
import rockface.api as rf

prj = rf.open("cuenca.rockface")
e = prj.earth()
e.set_crs(32725)
e.set_well("W-1", x=420000, y=7620000, datum_m=25, water_depth_m=1800)
e.set_horizon("Tope de la Sal", age_ma=113.0)
e.set_top("W-1", "Tope de la Sal", 4100.0)
print(e.tops("W-1"), e.check_framework())
print(rf.timescale.label(113.0, "es"))
```

## Límites y problemas comunes

* Un tope necesita la posición del pozo para tener x e y; un pozo sin posición guarda sus topes solo por la
  profundidad.
* Un pozo desviado necesita su trayectoria (Petro → Pozos) para la TVDSS y la posición de sus topes.
* La escala de tiempo llega a las épocas del Cenozoico, las series del Cretácico y del Pérmico y los subperíodos del
  Carbonífero; los pisos no están listados.

## Cobertura

COVERAGE PMA1 (capas como eventos fechados del marco), PMA3 (pozos, pseudopozos y topes) — RockFace Tempo 2.1.0.
