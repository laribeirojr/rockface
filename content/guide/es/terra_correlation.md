# RockFace Terra: correlación explicada

## Para qué sirve

Cuando las capas de los sondeos aún no tienen unidades, o cuando quiere comprobar las unidades que les dio, RockFace
propone qué capas de los distintos sondeos son la misma unidad, y dice por qué:

* cada capa recibe una **unidad propuesta** con su **confianza** (la probabilidad de que pertenezca a ella);
* cada enlace tiene sus **razones**: el mismo suelo principal, el mismo origen, descripciones y colores parecidos, el N
  del SPT, y el techo y la base frente a lo que predicen los sondeos vecinos;
* las **otras posibilidades** vienen en orden, para cada capa y para cada sondeo completo;
* usted **cambia** un enlace eligiendo otra posibilidad, y la correlación se recalcula con su elección;
* después las unidades se **escriben en las capas**, y la sección y el modelo 3D las usan.

En un sitio inventado, descrito como lo haría un geólogo de campo (palabras distintas para la misma unidad, algunas
unidades divididas en dos), la propuesta encontró las unidades verdaderas mucho mejor que agrupar las capas por el
nombre del material, y su confianza dijo con qué frecuencia acertaba.

## Antes de empezar

Una sección geológica (la pestaña **Secciones**) con al menos dos sondeos que tengan capas. Las descripciones con el
suelo principal y el secundario, el origen y el color, y los ensayos SPT, ayudan a la correlación. Los sondeos sin
posición quedan por su distancia a lo largo de la sección.

## Paso a paso

1. Abra **Secciones**, elija la sección y abra la pestaña **Unidades**.
2. Haga clic en **Proponer la correlación…**. Se abre una ventana con:
   * la tabla de las capas: sondeo, capa, profundidad, descripción, la unidad que tiene ahora, la unidad
     **Propuesta**, la **Confianza** (verde cuando es segura, ≥ 90 %; amarilla cuando es probable, 60–90 %; roja
     cuando es incierta) y las razones principales;
   * debajo, para la capa seleccionada, cada razón con su peso, las otras posibilidades y las mejores correlaciones
     de su sondeo;
   * la tabla de las unidades, donde **Escribir como** da a cada una el código que tendrá en las capas;
   * a la derecha, la hoja de la correlación: cada sondeo una columna, las unidades en colores, las líneas de enlace
     continuas cuando son seguras, a trazos cuando son probables, dobles y punteadas cuando son inciertas, cada una
     con su confianza.
3. Para cambiar un enlace, elija otra unidad en la columna **Propuesta**, o *unidad nueva*. La correlación se calcula
   de nuevo con su elección, y las elecciones hechas se mantienen hasta **Liberar los cambios**.
4. Dé los códigos a las unidades en **Escribir como** (por ejemplo, los códigos de su leyenda).
5. Haga clic en **Escribir las unidades en las capas**. Con **Solo capas sin unidad**, la capa que ya tiene unidad la
   conserva.
6. **Hoja de correlación…** escribe la hoja (PDF, DXF o Word); **CSV de la correlación…** escribe la tabla con la
   confianza, las alternativas y las razones de cada capa.

Cuando las capas ya tienen unidades, la ventana dice cuántas difieren de la propuesta: una comprobación rápida de una
correlación hecha a mano.

## Cómo funciona

* **Un sondeo a la vez.** El sondeo con más capas empieza la columna de las unidades. Cada sondeo siguiente (el más
  cercano a los ya hechos) se alinea con la columna por programación dinámica, manteniendo el orden de las unidades:
  los enlaces nunca se cruzan.
* **Qué puede pasar en un alineamiento.** Una capa es una unidad de la columna; dos o tres capas seguidas son una
  unidad (quien describió la dividió); una capa atraviesa dos unidades de la columna (eran una sola); una unidad falta
  (un acuñamiento, una lente, o debajo del fondo del sondeo); una capa es una unidad nueva.
* **La puntuación.** Cada posibilidad recibe la suma de los pesos de cada evidencia: el mismo suelo principal o no
  (el relleno y la roca nunca coinciden con un suelo natural), el mismo suelo secundario, el mismo origen, las
  palabras y los colores de las descripciones, el N del SPT, y el techo y la base frente a los sondeos más cercanos de
  la unidad. La dispersión esperada crece con la distancia entre los sondeos; se usa la distancia real, para que los
  sondeos proyectados en la sección desde lados opuestos no se tomen como vecinos.
* **La confianza.** La suma sobre todos los alineamientos posibles da la probabilidad de cada asignación: la
  confianza del enlace y las otras posibilidades en orden. Los mejores alineamientos de un sondeo son sus
  correlaciones alternativas.
* **Refinamiento.** Con todos los sondeos colocados, cada uno se alinea de nuevo contra todos los demás, y dos
  unidades que nunca se encuentran en un sondeo pero se parecen se unen cuando los sondeos aún les dan un orden.

## Desde un script

```python
s = prj.terra_example()
sec = s.sections()[0]["name"]
r = s.propose_correlation(sec)                    # unidades, capas (label, p, alternativas, razones), sondeos, enlaces
for x in r["layers"]:
    print(x["code"], x["index"], x["label"], round(x["p"], 2), x["alternatives"][:2])
r = s.propose_correlation(sec, fixed={"SP-08": {0: "new"}})        # un cambio: la capa 1 de SP-08 es unidad nueva
s.apply_correlation(r, names={"U1": "AL"}, only_empty=True)
s.write_correlation(r, "correlacion.pdf")         # o .dxf, .docx, .csv
rf.terra_correlation.explain(r["layers"][0]["reasons"][0], "es")
```

## Límites y problemas comunes

* La propuesta lee lo que dicen los perfiles. Dos unidades descritas igual, a la misma profundidad y con el mismo N,
  no se pueden separar; una confianza baja lo advierte.
* Una unidad descrita igual y dividida en el mismo punto en varios sondeos puede salir como dos unidades: únalas en
  **Escribir como** (el mismo código para las dos).
* Los sondeos sin capas (solo perfiles de cono o de dilatómetro) quedan fuera, salvo que la sección correlacione los
  ensayos.
* Escribir las unidades cambia las capas de los sondeos en todas las secciones y en el modelo 3D.

## Cobertura

Innovación TI2 de Terra — RockFace Terra 1.14.0.
