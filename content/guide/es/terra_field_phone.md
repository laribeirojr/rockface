# RockFace Terra: toma de datos de campo en el teléfono

## Para qué sirve

Registrar el campo en el teléfono, con o sin señal, y enviarlo al sitio cuando se alcanza la red:

* los sondeos más cercanos a usted, con su distancia y su rumbo, y una flecha que **lo lleva al sondeo**;
* **su posición** registrada en un sondeo, o un **sondeo nuevo** donde usted está;
* el **SPT**, una **capa**, un **nivel de agua**, una **muestra con sus datos de laboratorio** (humedad, límites,
  peso específico, penetrómetro de bolsillo), una **nota** y sus propios **formularios**;
* **fotos**, **vídeos** y **notas de audio**;
* un **mapa** del sitio con los sondeos, el límite, los mapas de fondo y usted.

## Antes de empezar

En la computadora del sitio, la página **Campo** de RockFace Terra (vea
[RockFace Terra: el equipo de campo, los paquetes de campo y la revisión](terra_field.md)): un miembro con el papel
*campo* y un código de acceso. El teléfono y la computadora en la misma red (el Wi-Fi de la oficina, o el punto de
acceso del propio teléfono).

## Paso a paso

1. En la computadora, **Campo** → **Teléfonos**: deje **HTTPS** marcado y haga clic en **Iniciar el servidor de
   campo**. La página muestra las direcciones a abrir.
2. En el teléfono, abra una de las direcciones en el navegador. La primera vez, el navegador pide confiar en el
   certificado del programa: acéptelo. Luego añada la página a la pantalla de inicio.
3. Escriba el **código de acceso** y un nombre para el teléfono, y toque **Entrar**. La aplicación guarda los datos
   del sitio: desde entonces abre sin señal.
4. **Sondeos** lista sus sondeos, los más cercanos primero. Toque un sondeo para ver sus capas y SPT y para
   registrar:
   * **Ir al sondeo**: la flecha, la distancia y el rumbo;
   * **Registrar mi posición aquí**: la posición del GPS, con su precisión;
   * **SPT**, **Capa**, **Nivel de agua**, **Muestra, lab.**, **Nota**, u otro formulario de **Formularios**;
   * **Foto** y **Vídeo** (la cámara), **Nota de audio** (toque otra vez para detener).
5. **+ Nuevo sondeo** crea un sondeo en su posición.
6. **Por enviar** lista lo que espera; con señal, toque **Sincronizar**. Después de la revisión, cada entrada muestra
   **aceptado**, **rechazado** (con el motivo) o **conflicto**.
7. En la computadora, las entradas llegan a **Campo** → **Revisión**.

## Opciones

| Campo | Qué cambia |
|---|---|
| HTTPS | El teléfono solo da la posición, la cámara, el micrófono y la aplicación sin señal a una página segura; HTTPS crea el certificado del propio programa |
| Puerto | El puerto del servidor de campo (8765) |
| Sondeos del miembro | El teléfono muestra y envía solo esos (los sondeos nuevos siempre se permiten) |
| Idioma | La aplicación sigue el idioma del teléfono: inglés, portugués o español |

## Cómo funciona

* La aplicación es una página web que el teléfono guarda (una aplicación web progresiva). Los datos del sitio, las
  entradas y los archivos quedan en el almacenamiento del teléfono hasta que se envían.
* Nada sale hacia un servicio externo: ni mapas de calles, ni fuentes, ni estadísticas de uso; el servidor es el
  programa RockFace.
* Las distancias y los rumbos usan la fórmula del haversine sobre una esfera de 6 371 km, la misma del programa.
* El autor de una entrada es el miembro cuyo código la envió.
* Las notas de audio se graban en WAV a 16 kHz, para que el programa las transcriba en la computadora (Whisper o
  Vosk). Para una nota dictada, el micrófono del propio teclado funciona en cualquier campo de texto.
* Los colores de la aplicación siguen la identidad de la instalación.

## Desde un script

```python
srv = s.field_server(port=8765, https=True)
srv.start()
print(srv.urls)          # las direcciones para los teléfonos
srv.poll()               # llámelo de vez en cuando: las entradas de los teléfonos a la bandeja
srv.stop()
```

## Límites y problemas comunes

* **El teléfono no abre la página**: el teléfono y la computadora deben estar en la misma red, y el cortafuegos de la
  computadora debe dejar pasar el puerto.
* **Sin posición, cámara o micrófono**: la página no es segura; use HTTPS y confíe en el certificado.
* **iPhone**: la flecha de la brújula necesita el permiso de movimiento; el rumbo en grados funciona sin él.
* Los mapas en el teléfono son las imágenes de fondo del sitio, reducidas; no hay mapas de calles.

## Cobertura

COVERAGE GD1, GD2, GD3, GD4, GD5, GD6, E2 — RockFace Terra 1.12.0.
