# RockFace Terra: el equipo de campo, los paquetes de campo y la revisión

## Para qué sirve

Organizar el trabajo de campo de un sitio y traer lo que el campo registra al sitio sin volver a escribirlo:

* el **equipo**: quién ve el sitio, quién envía entradas de campo, quién las revisa y quién gestiona el equipo;
* los **formularios de campo**: el SPT, una capa, un nivel de agua, una muestra con sus datos de laboratorio, el
  parte diario y sus propios formularios;
* los **paquetes de campo**: los datos del sitio llevados a una portátil o una tableta con RockFace, donde el
  **modo de campo** registra entradas sin señal; el paquete vuelve a la oficina;
* la **revisión**: toda entrada del campo (de un teléfono o de un paquete) espera en la bandeja del sitio hasta que
  un revisor la acepta o la rechaza, con un registro de quién decidió qué.

Los teléfonos del equipo usan la aplicación de campo de la página siguiente,
[RockFace Terra: toma de datos de campo en el teléfono](terra_field_phone.md).

## Antes de empezar

Un sitio con sus sondeos. Para las fotos, los vídeos y las notas de audio, una carpeta: por defecto la carpeta del
proyecto (`<proyecto>_media`); un proyecto en un servidor necesita una carpeta elegida en la pestaña **Equipo**.

## Paso a paso

1. Abra la pestaña **Campo**.
2. En **Equipo**, añada cada miembro: **Usuario**, **Nombre**, **Papel** y, si el miembro trabaja solo en algunos
   sondeos, **Sondeos** (códigos separados por comas). Haga clic en **Guardar el miembro**.
3. **Nuevo código de acceso** da el código del miembro para la aplicación del teléfono. Se muestra una vez; un
   código nuevo sustituye al anterior.
4. Para trabajar en otra computadora: en **Paquetes de campo**, elija el miembro (o todos los sondeos), deje
   **Con los mapas** marcado y haga clic en **Crear un paquete de campo…**. Copie el archivo `.rfield` a la portátil
   o la tableta.
5. En esa computadora, **Modo de campo en un paquete…** abre el paquete: elija el sondeo y el formulario, complételo
   y haga clic en **Guardar la entrada en el paquete**. Un código de sondeo que no está en el paquete se convierte
   en un sondeo nuevo.
6. De vuelta en la oficina, **Recibir un paquete de vuelta…** pone las entradas y los archivos del paquete en la
   bandeja.
7. En **Revisión**, la lista muestra lo que está **por decidir**. Seleccione una o más entradas y haga clic en
   **Aceptar**, o en **Rechazar…** con el motivo (el autor lo ve en el teléfono).
8. Una nota de audio: **Transcribir el audio** escribe su texto en esta computadora; el texto acompaña al adjunto.
   **Abrir el archivo** abre una foto, un vídeo o una nota de audio.
9. La pestaña **Registro** lista cada decisión: cuándo, por quién, el autor, el sondeo y el contenido.

## Opciones

| Campo | Qué cambia |
|---|---|
| Papel | **lector** ve; **campo** también envía entradas; **revisor** también acepta y rechaza; **gestor** también cambia el equipo |
| Sondeos | Los sondeos que el miembro ve y para los que envía entradas (vacío = todos); los sondeos nuevos siempre se permiten |
| Las entradas esperan revisión | Desactivado: las entradas se aplican al llegar (una sola persona en el campo) |
| Carpeta de fotos… | Dónde se guardan los archivos de campo; los adjuntos del sondeo apuntan allí |
| Con los mapas | El paquete lleva los mapas de fondo del sitio, reducidos para una pantalla pequeña |
| Formularios | Los cinco formularios de RockFace y los de sus conjuntos de plantillas (tipo *campo*): campos de número, profundidad, texto, opción o sí/no, cada uno con su unidad, y en qué se convierte el formulario — un SPT, una capa, una lectura de agua, una muestra con sus valores de laboratorio o una nota |

## Cómo funciona

* **Una entrada** lleva su tipo (un sondeo nuevo o corregido, una posición, capas, un SPT, una lectura de agua, una
  muestra, una nota, una foto, un vídeo o una nota de audio), el sondeo, el autor, el dispositivo, la hora y la
  revisión del sondeo sobre la que se hizo. Cada entrada tiene su propio identificador, así que una entrada enviada
  dos veces se guarda una vez.
* **Conflictos**: cada entrada aceptada avanza la revisión de su sondeo. Una entrada que cambia los datos, la
  posición o las capas de un sondeo y se hizo sobre una revisión anterior queda como **conflicto**: solo entra con
  **Aceptar el conflicto**.
* **Fallos**: una entrada cuyos valores el sitio rechaza (una profundidad bajo cero, un tipo de lectura que no
  existe) queda como **no se pudo aplicar**, con el motivo.
* **Las entradas aceptadas** cambian el sitio como si se escribieran en el programa: el SPT entra con sus tres
  tramos, la lectura de agua con su tipo, la posición convertida a las coordenadas del sitio, los archivos adjuntos
  al sondeo.
* **Los códigos de acceso** se guardan solo como hashes con sal; en el modo servidor los papeles del equipo siguen
  los del servidor (petrógrafo → campo, gestor → revisor, administrador → gestor).

## Desde un script

```python
s.set_member("ana", "Ana", "field", holes=["SP-03"])
s.set_member("rui", "Rui", "reviewer")
code = s.issue_code("ana")
e = s.form_entry("SPT (3 × 15 cm)", {"top_m": "12,0", "b1": 9, "b2": 11, "b3": 13}, "SP-03", author="ana")
s.receive_field([e])
s.accept_field([e["id"]], reviewer="rui")
s.field_package("ana.rfield", "ana")
s.receive_field_package("ana.rfield")
```

## Límites y problemas comunes

* Una nota de audio grabada por otra aplicación (no WAV) solo se transcribe con ffmpeg instalado; la aplicación de
  campo graba WAV.
* La revisión aplica una entrada a la vez, en el orden en que se hicieron; un conflicto sin decidir no detiene las
  demás.
* Un paquete pertenece a su sitio: el paquete de otro sitio se rechaza.

## Cobertura

COVERAGE E2, E28, GD5, GD6 — RockFace Terra 1.12.0.
