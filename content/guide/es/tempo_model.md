# RockFace Tempo: litologías y el modelo de cuenca

## Para qué sirve

Un **modelo de cuenca** dice de qué está hecha cada capa, cuándo se depositó y qué le pasó después. En la 2.1.0
usted construye el **modelo 1D** de un pozo o de un punto — la columna sobre la que corren todos los cálculos
siguientes — y la **biblioteca de litologías** que usa:

* la pestaña **Litologías** lista las litologías con su densidad de grano y la ley que convierte profundidad en
  porosidad, cada valor con su fuente; usted añade sus propias litologías y **mezclas**;
* la pestaña **Modelo de cuenca** hace un modelo en un pozo o un pseudopozo: una **capa** bajo cada horizonte, con
  su litología, su **papel** en el sistema petrolero (sobrecarga, sello, reservorio, roca generadora, infrayacente),
  su espesor actual y su **edad de depósito**; y los **eventos** que quitaron o interrumpieron el registro —
  **erosiones**, con el espesor erosionado, e **hiatos**.

A partir de la 2.2.0 el modelo da la historia de soterramiento; la 2.3.0 añade la temperatura y la madurez.

## Antes de empezar

* Horizontes con edad y, en el pozo, topes o superficies de profundidad para todos los horizontes (*RockFace Tempo:
  el modelo de la tierra, los pozos y la estratigrafía*; *RockFace Tempo: superficies, mapas y la sección de
  pozos*) — o la **Cuenca ILUSTRATIVA**, que ya tiene un modelo en ILLUSTRATIVE-T1.

## Paso a paso

1. Pestaña **Litologías**: la tabla muestra la densidad de grano de cada litología, la porosidad en superficie φ0, el
   coeficiente de compactación c, la porosidad a 1 y a 3 km, si compacta y la fuente.
2. Para añadir la suya: un **nombre**, la **densidad de grano**, **φ0** y **c** y la **fuente de los valores**; o una
   **mezcla** escrita como *shale 0.7; sandstone 0.3* (las fracciones suman 1). **Guardar la litología**. Las
   litologías de la propia biblioteca no se pueden cambiar: haga una copia con otro nombre.
3. Pestaña **Modelo de cuenca**: **Nuevo modelo 1D…** pide un nombre y un pozo. Las capas vienen del marco en ese
   pozo — primero los topes, las superficies de profundidad donde falta un tope —, cada una llamada *techo – base*,
   con las edades de sus dos horizontes como el tiempo de depósito.
4. Para cada capa elija una **litología** y un **papel**, ajuste el espesor o las edades si hace falta (por ejemplo,
   una capa cuyo depósito empezó después de la edad de su base) y pulse **Guardar las capas**.
5. Eventos: elija **erosión** o **hiato**, el horizonte donde ocurrió (el techo de la capa de abajo), el inicio y el
   fin en Ma y, en una erosión, el espesor erosionado; **Añadir el evento**. La tabla de eventos lista todo desde el
   más antiguo: el depósito de cada capa, el depósito de la sección erosionada después, la erosión, el hiato.
6. **Verificar** lista los problemas que señalaría un revisor: una capa sin litología o sin edades, una capa que
   empieza después de terminar, dos depósitos que se solapan, un evento fuera del tiempo entre las capas que lo
   rodean, dos eventos que se solapan.

## Cómo funciona

* La **porosidad con la profundidad** sigue la ley de Athy, φ = φ0·e^(−c·z), con z la profundidad bajo la superficie
  del sedimento en km. Los valores de lutita, arenisca, creta (*chalk*) y arenisca arcillosa son los de Sclater &
  Christie (1980); la halita y el basamento no compactan.
* Las **mezclas** toman la media aritmética de los parámetros de sus componentes, ponderada por las fracciones.
* **Erosión.** En una discordancia, la sección erosionada se depositó entre el fin de la capa de abajo y el inicio de
  la erosión, y se quitó durante la erosión; la tabla muestra ambas cosas, para que la historia de soterramiento de
  la 2.2.0 pueda reconstruirla.

## Qué se comprobó

* Los valores de la biblioteca con Sclater & Christie (1980): la lutita con φ0 0,63 y c 0,51 /km da 38 % de
  porosidad a 1 km y 14 % a 3 km; la arenisca (0,49; 0,27 /km), 37 % y 22 %.
* El modelo de la cuenca ILUSTRATIVA pasa todas las verificaciones; una capa dejada sin litología, o una erosión
  puesta dentro del depósito de la capa de arriba, se señala.

## Desde un script

```python
m = prj.tempo_example()                      # ILUSTRATIVO
for ly in m.layers():
    print(ly["name"], ly["lithology"], ly["role"], ly["from_ma"], ly["to_ma"], ly["thickness_m"])
m.set_layer("Top Albian", lithology="sandstone", role="reservoir")
m.add_event("hiatus", "Base Tertiary", 70.0, 66.0)
print(m.check(lang="es"))
e = prj.earth()
e.save_lithology("Marga (propia)", source="medidas del laboratorio", mixture=[("shale", 0.6), ("chalk", 0.4)])
m2 = prj.new_tempo_model("En W-7", well="W-7", lithologies={"Tope de la Sal": "halite"})
print(rf.lithology.porosity(rf.lithology.get(None, "shale"), 2000.0))
```

## Límites y problemas comunes

* En esta versión el modelo es 1D; el 2D (a lo largo de una sección) llega en la 2.6.0 y el 3D (a partir de mapas) en
  la 2.7.0.
* La biblioteca guarda las propiedades mecánicas (densidad y compactación); las térmicas llegan en la 2.3.0 y la
  permeabilidad en la 2.4.0.
* Un horizonte sin profundidad en el pozo del modelo queda fuera de la columna y lo señala el marco.

## Cobertura

COVERAGE PMA1 (capas con litología, papel y edad), PMA2 (erosión e hiato), PMA4 (el modelo 1D en un pozo o un
pseudopozo), PMB1 (la biblioteca de litologías, su editor y las mezclas) — RockFace Tempo 2.1.0.
