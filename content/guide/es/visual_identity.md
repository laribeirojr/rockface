# Identidad visual

## Para qué sirve

RockFace puede mostrar sus ventanas en su propia identidad o en la identidad de la institución para la que se generó
una edición: el logotipo de la institución en la parte superior de cada programa, sus colores en las pestañas, los
iconos, los botones y las selecciones, el nombre de la edición en la barra de estado, y los logotipos de RockFace y de
sus siete programas en los colores de la edición. Las funciones, los proyectos y los archivos son los mismos en
cualquier identidad.

## Antes de empezar

* La identidad de la institución viene solo en los instaladores de su edición. Donde no está instalada, la opción de
  abajo no aparece y los programas mantienen la identidad de RockFace.

## Paso a paso

1. En RockFace Petro: **Ver → Identidad visual** y la identidad deseada.
2. Todos los programas abiertos (Petro, Atlas, Explorer, Lab, MC) cambian de inmediato; la elección se guarda para el
   próximo inicio.
3. **Ver → Tema oscuro** sigue funcionando en ambas identidades; el encabezado con el logotipo queda blanco, el fondo
   para el que se dibujó el logotipo.

## Opciones

| Dónde | Qué cambia |
|---|---|
| **Ver → Identidad visual** (preferencia `brand`) | La identidad de los programas en este ordenador. |
| Variable de entorno `ROCKFACE_BRAND` | La identidad para una sesión, cuando no se eligió nada en el programa. |
| El instalador de una edición | La identidad con la que empiezan los programas. |

## Cómo funciona

El instalador de una edición trae su logotipo e indica su identidad como predeterminada. La identidad define la paleta
de la interfaz (ventana blanca, los colores de la institución en las acciones, la pestaña activa y la selección, con el
texto siempre con un contraste de 4,5:1 o más) y coloca un encabezado sobre la cinta o las barras de herramientas: el
logotipo a la izquierda, el programa y el proyecto abierto a la derecha, y una franja fina en los colores de la
institución. Cada identidad tiene su propio conjunto de logotipos: los iconos de las ventanas y de la barra de tareas,
el logotipo de la página de inicio, los botones que abren los programas y los accesos directos del instalador.

## Desde un script

```python
print(rf.visual_identity())        # {'current': ..., 'available': [...], 'name': ..., 'edition': ..., 'logos': ...}
rf.set_visual_identity("scivelyx") # la identidad propia de RockFace desde el próximo inicio
rf.logo("atlas", 256)              # el archivo del logotipo de Atlas en la identidad actual (PNG de 256 px)
rf.logo("mc", identity="scivelyx")   # el logotipo de MC en la identidad propia de RockFace
```

## Límites y problemas comunes

* La identidad no aparece: esta instalación no la trae; instale la edición que la trae.
* Las figuras y los informes exportados mantienen sus propios estilos; la identidad cambia solo las ventanas.

## Cobertura

O12 (la identidad visual de una edición).
