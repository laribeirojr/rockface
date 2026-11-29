# RockFace Explorer: los sondeos

## Para qué sirve

La manera de preguntar de Explorer — criterios, paneles, una pregunta en palabras — vuelta hacia los sondeos de una
obra de Terra: «¿qué sondeos tienen N > 30 por encima de 5 m?», «arcilla blanda con N menor que 4», «sondeos mixtos
con roca por debajo de 12 m», «nivel freático a menos de 2 m», «RQD < 50». La respuesta son los sondeos, las filas
que cumplieron la pregunta y tres paneles.

## Antes de empezar

Una obra de Terra en el proyecto, con sus sondeos, capas, SPT, lecturas de agua o maniobras.

## Paso a paso

1. **Explorer → Sondeos**, y elija la **Obra**.
2. Escriba una pregunta y pulse **Preguntar** (español, inglés o portugués). La pregunta se convierte en criterios en
   la tabla de abajo, donde se pueden cambiar; las palabras no usadas se listan bajo la tabla.
3. O arme los criterios a mano: **Añadir un criterio**, luego elija *de* qué (el sondeo, una capa, un SPT, una
   lectura de agua, una maniobra, una muestra), el campo, el operador y el valor (y un segundo valor para *entre*;
   para *es uno de*, valores separados por comas). **Buscar**.
4. **Los grupos de criterios**: *todos* (el sondeo debe cumplir cada grupo) o *cualquiera*.
5. La tabla lista, para cada sondeo encontrado, las filas que cumplieron la pregunta (el SPT, la capa, la lectura…)
   con su profundidad. Los paneles muestran el N según la profundidad de los sondeos encontrados (marcados los
   ensayos que cumplieron la pregunta), los tipos de sondeo y sus profundidades finales.

## Cómo funciona

* **La misma fila.** Los criterios de un mismo tipo los cumple **una** fila: «N > 30 por encima de 5 m» pide un SPT
  con N > 30 que además esté por encima de 5 m, no un sondeo con algún N > 30 y algún ensayo por encima de 5 m. En la
  obra sintética ILUSTRATIVA, «N > 15 por encima de 5 m» encuentra 4 sondeos; la lectura suelta habría encontrado 26.
* **Lo que sabe cada tipo de fila**: el sondeo (tipo, profundidad final, cota del terreno, estado, el agua más somera,
  seco cuando todas las lecturas fueron secas, el mayor N, el número de capas); la capa (techo, base, espesor,
  material, origen, las dos texturas, color, compacidad o consistencia, unidad, descripción); el SPT (profundidad, N,
  rechazo, cota, y el origen, la textura, el estado y el material de la capa en que se hincó); la lectura de agua
  (profundidad, seco, tipo, fecha, carga); la maniobra (techo, base, recuperación, RQD); la muestra.
* **Las palabras.** La pregunta se lee por reglas, en los tres idiomas a la vez: el N («NSPT», «N», «golpes»),
  longitudes en metros («por encima de 5 m» es más somero que 5 m, «por debajo de 10 m» más profundo), el agua, el
  RQD y la recuperación, la profundidad final («sondeos de más de 15 m»), la cota, el espesor, los materiales y sus
  adjetivos («arcilla», «arcilloso»), los orígenes (suelo residual, saprolito, aluvión, coluvión, relleno…), los
  estados (blanda, firme, suelta, compacta…) y los tipos de sondeo (sondeos mixtos, piezómetros, pozos de monitoreo,
  CPT…). Los materiales pedidos junto con un N van al SPT («arcilla blanda con N menor que 4» es un SPT hincado en una
  arcilla blanda); con una profundidad, a la capa («roca por debajo de 12 m» es una capa de roca cuya base pasa de
  12 m). No se usa ningún modelo ni ningún servicio.

## Qué se comprobó

* 34 preguntas escritas junto con las reglas (en los tres idiomas) se leyeron todas en los criterios esperados. Otras
  20, escritas después y guardadas aparte, se leyeron bien al primer intento en 18 casos (90 %); los dos fallos
  («passa de 25», «roca con recuperación por debajo de 80 %») se corrigieron, y las pruebas conservan los dos
  conjuntos.
* La regla de la misma fila y la unión de los grupos por *todos* o *cualquiera* se comprueban con las filas de la obra
  sintética.

## Desde un script

```python
s = prj.terra_example()
r = s.query_holes("¿qué sondeos tienen N mayor que 15 por encima de 5 m?")
print(r.count(), r.holes)
for code in r.holes:
    print(code, [(x["depth"], x["n"]) for x in r.rows[code]["spt"]])
q, sobrantes = s.ask_holes("arcilla blanda con N menor que 4")
import rockface.api as rf
q = rf.terra_query.Query([rf.terra_query.Criterion("run", "rqd", "<", 50),
                          rf.terra_query.Criterion("hole", "kind", "in", ["SM"])])
print(s.query_holes(q).holes, s.holes_dashboard(q)["rqd"])
```

## Límites y problemas comunes

* Las reglas conocen las palabras usuales; una pregunta que no pueden leer deja sus palabras listadas: cambie los
  criterios a mano.
* «Por encima» y «por debajo» con una longitud son profundidades (por encima = más somero); con un número solo son
  mayor y menor.
* Una pregunta sobre cantidades de ensayos («al menos tres SPT con…») se lee como un ensayo con esos valores.

## Cobertura

Innovación TI6 de Terra — RockFace Explorer 1.23.0.
