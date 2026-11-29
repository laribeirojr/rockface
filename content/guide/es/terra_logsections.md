# RockFace Terra: secciones de perfiles, 3D y archivos de proyecto

## Para qué sirve

Una sección de perfiles pone lado a lado los perfiles de algunos sondeos a lo largo de una línea y une sus capas de
sondeo a sondeo: la forma más rápida de ver cómo se adelgaza una arena, dónde termina una lente de arcilla o cómo
buza una capa guía. RockFace la dibuja a partir de las tablas de la obra, con las capas ya conectadas, y escribe los
contactos y los sondeos para programas 3D.

## Antes de empezar

* Los sondeos necesitan coordenadas; para una sección colgada en la cota, también sus cotas.
* Las capas vienen de una tabla de litología o de intervalos (vea *Tablas de datos*), de las capas de los propios
  sondeos, o de topes con nombre — una tabla de profundidad con una columna de nombre, como las marcas de capa tomadas
  de un perfil escaneado (vea *Diseñador de perfiles*) o un archivo de topes abierto en **Tablas**.
* Abra las secciones con **Tablas → Secciones de perfiles…**, o elija los sondeos en el mapa: **Tablas → Mapa de
  sondeos…**, **Elegir sondeos**, haga clic en los sondeos en orden a lo largo de la sección (otro clic quita uno) y
  luego **Hacer una sección de perfiles…**.

## Paso a paso

1. **Nueva…**: un nombre y los sondeos, en orden. **Sondeos, en orden** puede cambiarse después.
2. Lo que se dibuja en cada sondeo:
   * un **diseño de perfil** (vea *Diseñador de perfiles*): sus columnas — curvas, litología, zonas, textos — lado a
     lado en cada sondeo;
   * sin diseño, una banda rellena por las capas.
3. **Conectar**: la litología (una tabla de litología y su columna de palabra clave, o las capas de los sondeos), una
   columna de zonas de una tabla de intervalos, o los topes de una tabla de topes.
   * Los sondeos vecinos se unen por las capas que comparten, en orden. Una capa que solo aparece en uno de los dos
     termina a medio camino, en cuña.
   * **Conectar a mano…**: una línea entre dos profundidades de dos sondeos, discontinua.
   * **Cortar una conexión…**: quita una conexión automática.
   * **Proponer (correlación)…** (1.22.0): la correlación explicada une las capas de los sondeos en unidades, cada una
     con su confianza; **Conectar por estas unidades** pone **Conectar** en la correlación explicada, los enlaces por
     debajo de 0,7 a trazos y cada enlace por debajo de 0,95 con el valor de su confianza.
4. **Relleno** entre las líneas, por un **esquema** (vea *Diseñador de perfiles*) o con un color y una trama propios
   de cada capa; **Líneas de conexión** sí o no.
5. **Espaciado**: las **distancias reales** a una escala horizontal 1:N, o **espaciado igual** con un espacio en
   milímetros. La **escala vertical** 1:N da las profundidades.
6. **Colgada en**:
   * **cota**: cada sondeo en la cota de su boca, con un eje de cotas;
   * **profundidad**: todas las bocas arriba, con un eje de profundidades;
   * **un marcador (aplanada)**: el marcador — el nombre de un tope o una capa — a la misma altura en todos los
     sondeos. Los sondeos sin él quedan colgados en su boca y se listan bajo el dibujo.
7. **Sondeos desviados**: **verticales en la boca**, o **a lo largo de su trayectoria**: las capas dibujadas como una
   banda sobre la trayectoria proyectada en la sección, y las conexiones llegan a la trayectoria.
8. **Encabezados con distancias**: el sondeo, su cota y la distancia al anterior.
9. **Exportar**:
   * la sección en PDF, DXF, DWG, Word, SVG, EPS, EMF o imagen;
   * **Contactos como XYZ…**: cada contacto con su sondeo, nombre, profundidad medida, TVD, x, y y cota, para
     programas de mallas y 3D;
   * **Sondeos en 3D (VTK)…**: las trayectorias como polilíneas, con la profundidad medida, la litología y las
     columnas de una tabla de profundidad como datos de los puntos (ParaView y otros programas 3D); **(OBJ)…**: las
     trayectorias como polilíneas.
10. **Vista 3D…**: los sondeos en una vista oblicua, girada e inclinada, con exageración vertical, coloreados por la
    litología o por una curva de una tabla de profundidad; exportada en PDF, PNG o SVG.
11. **Archivos de proyecto**: **Tablas → Exportar → Guardar como archivo de proyecto (.rfterra)…** guarda en un solo
    archivo las tablas de la obra, los diseños de perfil, los esquemas, los mapas base, el mapa de sondeos, el
    sistema de coordenadas y las secciones de perfiles; **Abrir un archivo de proyecto (.rfterra)…** los trae a esta
    u otra obra (los elementos del mismo nombre se reemplazan).

## Cómo funciona

* Las capas de dos sondeos vecinos se emparejan por la mayor secuencia común de sus nombres: el mayor número de capas
  unidas en orden, sin que dos líneas de conexión se crucen. Una capa que aparece dos veces en un sondeo guarda su
  aparición (`sand#2`).
* La profundidad baja a la escala vertical: 1:200 da 5 mm por metro. En la cota, la boca más alta queda arriba;
  aplanada en un marcador, cada sondeo se desplaza para que su marcador caiga en la misma línea.
* Con espaciado real, el lugar de un sondeo es la distancia a lo largo de la línea de sondeo a sondeo, a la escala
  horizontal.
* A lo largo de la trayectoria, un punto del sondeo se sitúa por su TVD y por su desplazamiento horizontal en la
  dirección de la sección en ese sondeo.

## Desde un script

```python
s = prj.terra_example()
s.new_log_section("A-A", ["SP-01", "SP-02", "SP-03"], hscale=1000, vscale=200)
s.write_log_section("A-A", "A-A.pdf")
s.write_log_section_contacts("A-A", "contactos.csv")
print(s.holes_along([(583000, 7277000), (583400, 7277150)], 20.0))
s.write_holes_vtk("sondeos.vtk")
s.write_project("obra.rfterra")
```

## Límites y problemas comunes

* Solo se conectan sondeos vecinos; una capa no se sigue más allá de un sondeo que no la tiene.
* El relleno entre dos líneas toma el color de la capa superior del sondeo de la izquierda.
* Una sección es una hoja del tamaño que necesite; ajuste las escalas para que quepa en una página.
* La vista 3D es un dibujo, no una escena interactiva; los archivos VTK se abren en programas 3D.

## Cobertura

COVERAGE ST25, ST26, ST27, ST28 — RockFace Terra 1.20.0.
