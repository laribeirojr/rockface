# RockFace Terra: movimiento de tierras y sus volúmenes

## Para qué sirve

Planificar el movimiento de tierras de un sitio en etapas de construcción y medirlo:

* **plataformas**: un contorno a una cota, con los taludes de su corte y de su relleno;
* **movimientos lineales**: un camino, un canal o una zanja a lo largo de un eje, con su rasante, ancho y taludes;
* **objetos externos**: una superficie de proyecto leída de DXF, LandXML o una tabla;
* el **corte y el relleno** de cada objeto y etapa, y el **corte de cada unidad geológica** — cuánta arcilla, arena o
  roca se excava.

## Antes de empezar

Un sitio con terreno (puntos de levantamiento, o al menos las bocas de los sondeos). Para el corte por unidad, un
modelo geológico (vea [RockFace Terra: el terreno y el modelo geológico 3D](terra_model.md)).

El sitio de ejemplo tiene dos etapas: una plataforma al oeste y un canal de drenaje a lo largo del valle.

## Paso a paso

1. Abra la pestaña **Modelo 3D** y luego **Movimiento de tierras**.
2. **Nueva etapa** añade una etapa; dele un nombre. Las etapas corren en orden: cada una parte del terreno que dejó la
   anterior.
3. Añada los objetos de la etapa en la tabla:
   * **Tipo**: platform, line o surface;
   * **Modo**: corte y relleno (`cut_fill`), solo corte (`cut`) o solo relleno (`fill`);
   * **Cota**, **Ancho**, **Talud de corte** y **Talud de relleno** (horizontal por 1 vertical);
   * **Geometría**:
     * una plataforma: su contorno, `x y; x y; …`;
     * una línea: su eje, luego `|`, luego su rasante como `distancia cota; …` (por ejemplo
       `0 0; 100 0 | grade: 0 9,5; 100 8,5`);
     * una superficie: `points: x y z; …`.
4. **Importar un objeto…** lee una superficie de proyecto de DXF, LandXML o una tabla a la etapa.
5. Haga clic en **Calcular los volúmenes**. La tabla muestra cada etapa y objeto con su corte y relleno, y el corte de
   cada unidad.
6. **Hoja de movimiento de tierras…** escribe la planta de todas las etapas, con el corte en rojo y el relleno en
   verde, y la tabla de volúmenes. **Terreno después (LandXML, DXF)…** escribe el terreno después de la última etapa.

## Opciones

| Campo | Qué cambia |
|---|---|
| Modo | Corte y relleno hace del terreno el proyecto; solo corte lo baja; solo relleno lo sube |
| Talud de corte, talud de relleno | Los taludes alrededor de una plataforma o línea, horizontal por 1 vertical (1,5 = 1,5 : 1) |
| Ancho | El ancho de la base de un movimiento lineal |
| Rasante | Las cotas a lo largo del eje de una línea, interpoladas entre los puntos |

## Cómo funciona

* **Una plataforma**: dentro de su contorno el terreno pasa a su cota. Fuera, el talud de corte sube y el de relleno
  baja con la distancia al contorno, hasta encontrar el terreno.
* **Una línea**: en cada punto, la distancia a lo largo del eje da la rasante y la distancia transversal da el talud.
  Los extremos de la línea se cortan en escuadra.
* **Una superficie**: la superficie de proyecto reemplaza el terreno dentro de su contorno (o su envolvente).
* **Volúmenes**: en una malla, la diferencia entre el terreno antes y después, por la regla del trapecio. El corte de
  una unidad es la parte del corte entre el techo y la base de la unidad en el modelo geológico.

## Desde un script

```python
s.set_earthwork_stages([
    {"name": "Etapa 1", "objects": [{"kind": "platform", "outline": [[x0, y0], [x1, y0], [x1, y1], [x0, y1]],
                                     "z": 20.0, "cut_slope": 1.0, "fill_slope": 1.5}]},
    {"name": "Etapa 2", "objects": [{"kind": "line", "axis": [[xa, ya], [xb, yb]], "grade": [[0, 19.0], [300, 15.0]],
                                     "width": 3.0, "cut_slope": 1.5, "mode": "cut"}]}])
r = s.earthworks()                 # {"stages": [{name, cut, fill, objects, units}], "total": {cut, fill, net}}
s.earthworks_sheet("movimiento.pdf")
rf.earthworks.read_object("proyecto.xml")    # un objeto externo
```

## Límites y problemas comunes

* Los volúmenes son tan finos como la malla. La celda es cerca de 1/300 del tamaño del terreno; en un script, use una
  menor para obras pequeñas.
* Los taludes son planos simples desde el borde del objeto: las bermas y el drenaje se dibujan como objetos o etapas
  aparte.

## Cobertura

COVERAGE GE1, GE2, GE3, GE4 — RockFace Terra 1.11.0.
