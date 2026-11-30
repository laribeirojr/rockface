# RockFace Tempo: superficies, mapas y la sección de pozos

## Para qué sirve

Un modelo de cuenca se hace con **superficies**: la profundidad de cada horizonte en el área. En la pestaña
**Superficies** de Tempo usted las trae, las hace a partir de puntos o de los topes de los pozos, las combina, las
ajusta a los pozos y las guarda; la pestaña **Mapa** dibuja cualquiera con sus curvas de nivel y los pozos, y la
pestaña **Sección de pozos** correlaciona los topes de varios pozos.

## Antes de empezar

* El sistema de coordenadas del proyecto definido y horizontes con topes en pozos que tienen posición (*RockFace
  Tempo: el modelo de la tierra, los pozos y la estratigrafía*) — o la **Cuenca ILUSTRATIVA**.
* Mallas de otros programas en archivos de texto **ZMAP+**, **IRAP clásico ASCII** o **XYZ**.

## Paso a paso

1. **Importar una malla o puntos…** lee un archivo ZMAP+ o IRAP como malla del proyecto; un archivo XYZ de puntos
   dispersos se convierte en un objeto de *puntos*, listo para interpolar.
2. **Interpolación en malla**: elija los datos (*topes de* un horizonte, o un objeto de puntos), el **método**, la
   geometría (una malla nueva alrededor de los datos con su **celda** y su **margen**, o los mismos nodos de una
   malla existente), la **tensión** (solo en la curvatura mínima), un nombre y el horizonte al que pertenece, y pulse
   **Hacer la malla**. El informe da el desajuste en los puntos; el krigeado guarda también el mapa de su error típico.
3. **Calculadora de mapas**: malla A, una operación (+, −, ×, ÷, mínimo, máximo, isócora) y malla B o un número. La
   isócora de dos mallas de profundidad es el espesor entre ellas (nunca negativo).
4. **Ajustar a los topes de pozo**: una superficie ligada a un horizonte se corrige para que pase por los topes de
   ese horizonte — el desajuste en cada tope se interpola y se suma, desapareciendo lejos de los pozos, y la forma
   entre los pozos se mantiene. Se guarda una malla nueva; la original queda.
5. **Exportar la malla…** escribe ZMAP+ (.zmap), IRAP clásico ASCII (.irap) o XYZ (.xyz), según la extensión.
6. Pestaña **Mapa**: elija una malla; **Curvas de nivel** e **Intervalo** (automático o escrito); **Guardar el
   mapa…** escribe PDF, DXF, SVG o PNG, con la barra de colores, los pozos, la barra de escala, el norte y el sistema
   de coordenadas.
7. Pestaña **Sección de pozos**: marque los pozos (arrastre para reordenar), elija **Horizontalizar en** un horizonte
   o deje en profundidad, **Dibujar la sección** y **Guardar la sección…**. Los intervalos se colorean por horizonte y
   los topes se unen de un pozo a otro.

## Cómo funciona

* **Mallas.** Una malla es regular — nodos en *x0 + i·dx*, *y0 + j·dy*, con rotación opcional — con nodos sin definir
  donde no hay datos. Las mallas del proyecto se guardan comprimidas dentro del archivo del proyecto.
* La **curvatura mínima** halla la superficie más suave que pasa por los puntos (Briggs, 1974), resuelta como un
  problema de mínimos cuadrados disperso; la **tensión**, entre 0 y 1, relaja la curvatura hacia una membrana, lo que
  evita oscilaciones entre datos empinados (Smith & Wessel, 1990). La **triangulación** es lineal dentro de la
  envolvente de los datos; el **inverso de la distancia** pondera los puntos más cercanos por una potencia de su
  distancia; el **punto más cercano** copia el valor del punto más próximo; el **krigeado** usa el variograma ajustado
  a los puntos (como el modelo 3D de RockFace Terra) y da su error.
* **Ajuste**: kriga los desajustes en los topes con media conocida igual a cero (krigeado simple, covarianza gaussiana
  con alcance igual a la mediana de la distancia entre topes vecinos) y los suma: los topes se respetan y la
  corrección desaparece lejos de los pozos. Con uno o dos topes, toda la superficie se desplaza por el desajuste medio.
* **Formatos.** El ZMAP+ se escribe columna por columna, de la fila de arriba hacia abajo, con su valor nulo; el IRAP
  clásico ASCII, fila por fila desde el origen; los dos se leen de nuevo iguales. El XYZ son tres columnas separadas
  por espacios, comas o tabuladores.

## Qué se comprobó

* En la cuenca ILUSTRATIVA, con 80 puntos de una superficie suave conocida: curvatura mínima con 1,9 m de RMS y
  krigeado con 3,2 m dentro de la envolvente de los datos.
* Ajustar las ocho superficies interpretadas (hechas con un error suave de hasta 25 m) a los topes de los seis pozos
  bajó el error de siete de ellas; el RMS medio en el área pasó de 7,2 a 6,1 m. Interpolar los desajustes por
  curvatura mínima empeoró seis de las ocho — por eso no es el método por defecto.
* Las mallas escritas en ZMAP+ e IRAP y leídas de nuevo dan los mismos valores y la misma geometría; la disposición
  de ambas se comprobó con el código fuente de un lector abierto independiente.

## Desde un script

```python
e = prj.earth()
rep = e.grid_points("Tope de la Sal", "Tope de la Sal (krigeado)", method="kriging", cell_m=500, margin_m=2000)
print(rep["n"], rep["misfit_rms"])
e.tie_grid("Top Salt (ILLUSTRATIVE interpretation)")
e.write_grid("Tope de la Sal (krigeado)", "tope_sal.zmap")
e.import_grid("base.irap", horizon="Base de la Sal")
e.write_map("tope_sal.pdf", "Tope de la Sal (krigeado)")
e.write_section("seccion.pdf", ["W-1", "W-2", "W-3"], flatten_on="Tope de la Sal")
```

`rf.Grid`, `rf.read_grid`, `rf.write_grid` y `rf.grid_points` funcionan sin proyecto.

## Límites y problemas comunes

* El krigeado necesita una malla sin rotación.
* El CPS-3 ASCII todavía no se lee; expórtelo como ZMAP+ o IRAP clásico ASCII desde el otro programa.
* Interpolar fuera de la envolvente de los datos extrapola (la triangulación lo deja sin definir): mantenga el margen
  moderado.
* Una superficie sin horizonte no se puede ajustar: dele su horizonte al hacerla o al importarla.

## Cobertura

COVERAGE PMA5 (mapas como entrada del modelo: cargados, creados, editados, remuestreados) — RockFace Tempo 2.1.0.
