# RockFace Terra: dictado en el campo

## Para qué sirve

Diga el registro de un sondeo como se lo diría a un colega, y RockFace lo lee en sus campos:

* **capas**: "de dos a cuatro y medio metros, arcilla limosa, roja, blanda, con gravas" — las profundidades, el suelo
  principal y el secundario, el color, la consistencia o compacidad y el origen;
* **SPT**: "SPT a los cinco metros: cuatro, cinco, seis"; "treinta en doce" (30 golpes en 12 cm); "peso propio
  treinta";
* **agua**: "nivel de agua a dos coma tres metros, inicial"; "sondeo seco";
* **el fin del sondeo**: "fin del sondeo a doce coma cuarenta y cinco metros, rechazo";
* **muestras**: "muestra siete de seis a seis coma cuarenta y cinco".

Funciona en portugués, inglés y español, con los números dichos en palabras o escritos en cifras. La voz se reconoce
en la computadora, sin red, con los mismos reconocedores del dictado en el microscopio.

Nada se escribe sin que usted lo marque: cada propuesta muestra las palabras de donde salió, y una propuesta con
dudas viene sin marcar.

En el teléfono, grabe una **nota de audio** en el sondeo. En la oficina, **Leer el dictado** la convierte en entradas
que esperan la revisión como las demás. Mio también le dice qué está **pendiente** en un sondeo, por escrito o por
voz.

## Antes de empezar

* Para hablar hace falta un modelo de voz (Whisper o Vosk), descargado una vez en **Modelos de voz…**, como en el
  dictado del microscopio. Para escribir, nada.
* El sondeo debe existir en el sitio.

## Paso a paso

1. En la computadora: seleccione el sondeo en la lista, abra su pestaña y haga clic en **Dictar…**.
2. Haga clic en **Escuchar** y hable, o escriba en el cuadro. Cada frase se lee al momento; también está el botón
   **Leer**.
3. Revise la tabla. **Qué** dice si es capa, SPT, agua, muestra, fin o nota. **Leído como** muestra el suelo, el
   color y el estado, o el SPT como en la libreta de campo. **Oído** muestra las palabras usadas. **Dudas** dice por
   qué una línea viene sin marcar: sin profundidad, base sobre el techo, estado que no corresponde al suelo, SPT que no
   cuadra, profundidad supuesta a partir del último SPT, o palabras que no se pudieron leer.
4. Marque o desmarque y haga clic en **Escribir lo marcado en el sondeo**. Una capa dictada ocupa su lugar entre las
   capas del sondeo: las partes de las antiguas que cubre se recortan. El SPT recibe su muestra, y el fin del sondeo
   recibe su motivo.
5. **En el campo, sin señal** (el modo de campo del programa, sobre un paquete de campo): elija **Dictado (capas, SPT,
   agua, fin)** y hable o escriba. Lo leído con certeza se vuelve entradas del paquete, y el resto queda en una nota.
6. **Desde el teléfono**: en **Campo → Revisión**, seleccione la nota de audio y haga clic en **Leer el dictado**. La
   nota se transcribe antes, si hace falta. Las capas, el SPT, el agua, las muestras y el fin se vuelven entradas del
   mismo autor, enlazadas a la nota, y lo que no se pudo leer queda en una nota.
7. **Pregunte a Mio**: "¿qué falta en el SP-03?", "o que falta no SP-03?", "what is missing in SP-03?". Mio enumera los
   pendientes de la revisión del sondeo y las entradas de campo que aún esperan. Puede escribir la pregunta o usar el
   micrófono de Mio.

## Cómo funciona

* **Limpieza:** se quitan las frases que los reconocedores inventan en el silencio, las palabras de quien piensa
  mientras habla ("hã", "então", "uh", "bueno") y la palabra dicha dos veces seguidas. Los números mantienen sus
  repeticiones, porque "dos, dos" son dos golpes. En inglés, "um" es una pausa, no "one".
* **Ítems:** el texto se corta en las frases, en las palabras que empiezan otro tipo de entrada (SPT, agua, muestra,
  fin del sondeo) y en un nuevo rango de profundidad ("de … a …", "hasta …"). Así funciona también sin puntuación,
  como la entregan algunos reconocedores.
* **Vocabulario:** los suelos, los orígenes y los estados son los nombres del propio programa en los tres idiomas, con
  los adjetivos ("siltosa", "sandy", "arcillosa") y sinónimos ("rijo", "fofo", "firm"). Los códigos escritos son los
  del programa, así que tramas, estados y revisiones funcionan como en las capas escritas a mano.
* **Números:** "dos coma tres", "dois vírgula três", "two point three", "un metro y medio", "four and a half". Un SPT
  son tres segmentos de 15 cm, salvo que se diga la penetración ("treinta en doce"). El N es la suma de los dos
  últimos, y un "N" dicho que no coincide es una duda.

## Desde un script

```python
s = prj.terra_example()
r = s.read_dictation("SP-03", "SPT a los trece metros: diez, doce, quince.")
print([(i["kind"], i["fields"], i["doubts"]) for i in r["items"]])
s.apply_dictation("SP-03", "De once a doce metros, limo arenoso, compacto. SPT a los doce metros: 20, 25, 30.")
s.field_dictation(entry_id)                       # una nota de audio de la bandeja de entrada, ya transcrita
rf.terra_dictation.interpret("De 0 a 2 m, arcilla limosa, roja, blanda.").to_dict()
```

## Límites y problemas comunes

* El reconocimiento es tan bueno como el modelo de voz y el micrófono. Lea la columna **Oído** antes de escribir.
* Un SPT dicho solo con el N ("N nueve") no se escribe: diga los tres segmentos.
* Una capa dicha sin profundidades, o con "hasta" cuando el techo no es la base de la última capa, necesita la
  profundidad; viene sin marcar.
* El teléfono no reconoce la voz por sí mismo (necesitaría red). Graba la nota de audio, y la computadora la lee.

## Cobertura

Innovación TI3 de Terra — RockFace Terra 1.15.0.
