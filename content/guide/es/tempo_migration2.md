# RockFace Tempo: migración por las rocas, sellos, fallas y biodegradación

## Para qué sirve

La trayectoria de flujo en una capa conductora (*RockFace Tempo: migración, acumulaciones y las fases del petróleo*)
responde adónde va el petróleo una vez dentro de la conductora. Esta página trata de todo lo que la rodea: cómo sale
el petróleo de la roca generadora y atraviesa las rocas de encima, qué altura de columna sostiene un sello antes de
que el petróleo lo rompa, qué fallas detienen el flujo y cuáles lo dejan pasar, qué hacen las bacterias al petróleo
de un reservorio frío y adónde fue a parar cada kilogramo expulsado. La pestaña **Migración** da, en una sección o un
modelo 3D:

* cuatro **métodos**: la trayectoria de flujo en la conductora, la **percolación invasiva** por todas las celdas, el
  **flujo de Darcy** por todas las celdas y el **híbrido** de ambos (percolación en las rocas permeables, Darcy en las
  apretadas);
* la **presión capilar de entrada** de cada roca a partir de su permeabilidad y la **altura de columna** que sostiene
  cada sello — por encima, el petróleo se fuga por el sello (primero el gas);
* **fallas** dibujadas como trazas en el proyecto, cada una abierta, cerrada o sellante por la arcilla arrastrada en
  ella (la **razón de arcilla de falla**, SGR), con la presión de entrada que resulta;
* la **biodegradación** de las acumulaciones más frías que 80 °C, componente por componente, de modo que el grado API
  baja, y la esterilización de los reservorios que alguna vez estuvieron más calientes;
* el **seguimiento de las rocas generadoras**: cuánto de cada acumulación vino de cada generadora;
* el **balance de masa** por componente y por generadora: cargado, en las acumulaciones, retenido en las
  trayectorias, fuera del modelo, fugado por el sello, biodegradado;
* una figura de la **saturación de petróleo de las celdas** a lo largo de una sección (o de la columna de petróleo de
  cada columna de un modelo 3D) y el **balance de masa** en barras, ambos también en CSV.

## Antes de empezar

* Una **sección** o un **modelo 3D** con roca generadora, como para la trayectoria de flujo. **Crear la sección
  ILLUSTRATIVE con una ventana en la sal** escribe una inventada: la sección ILLUSTRATIVE T2–T1–T5 con la sal
  sustituida por arenisca entre 6 y 10 km — una ventana por la que la generadora bajo la sal carga la arenisca de
  encima — y una falla ILLUSTRATIVE al este de T1, sellante por su arcilla de falla, con un salto de 150 m.
* Para las fallas: sus **trazas** en el proyecto (objetos de tipo falla, líneas en planta, dibujadas o importadas en
  *RockFace Tempo: el modelo de la tierra, pozos y estratigrafía*).
* Las permeabilidades del modelo de presión (*RockFace Tempo: presión, porosidad y permeabilidad*): de ellas salen las
  presiones de entrada, las alturas de columna y el flujo de Darcy.

## Paso a paso

1. Pestaña **Migración**, **Modelo o mapa**: la sección o el modelo 3D.
2. **Método**: *trayectoria de flujo en la capa conductora* (por defecto), *percolación invasiva*, *flujo de Darcy* o
   *híbrido*.
3. **Sello de la capa conductora**: por defecto la capa de encima; su **presión de entrada** *de su permeabilidad*, o
   un valor en MPa. **Conductora desde (híbrido)**: la permeabilidad por encima de la cual una roca es conductora en
   el método híbrido (0,1 mD por defecto).
4. **Biodegradación**: encendida o apagada, la temperatura por encima de la cual se detiene (80 °C) y el **flujo** a
   40 °C y menos (10⁻⁴ kg por m² de contacto agua–petróleo por año, por defecto).
5. **Fallas**: **+** añade una fila; elija la traza, su propiedad (*abierta*, *cerrada*, *arcilla de falla*), su salto
   (m) y, si la conoce, su razón de arcilla de falla (%); en blanco, la razón sale de las capas sobre el salto.
6. **Guardar y calcular**. El resumen añade, para cada acumulación, qué limita su columna (punto de derrame, sello,
   falla sellante o no llena), su biodegradación (activa, esterilizada, demasiado caliente, apagada, no es un
   reservorio) y cuánto vino de cada generadora; y las masas retenidas en las trayectorias, fugadas por el sello y
   biodegradadas.
7. En los paneles: **Celdas: saturación de petróleo** (en los métodos de percolación, Darcy e híbrido) y **Balance de
   masa por componente y fuente**, junto al mapa, la sección y la envolvente de fases. **Exportar el balance de masa
   (CSV)…** escribe la tabla por componente.

## Cómo funciona

* **Presión de entrada de una roca.** La presión capilar que necesita el petróleo para entrar en una roca mojable al
  agua, a partir de su permeabilidad k (mD): Pe = 9·k^−0,5 psi para k por encima de 0,00033 mD y 100·k^−0,2 psi por
  debajo — la correlación de Djaouti, Egermann & Hennebelle (2013), que sigue a Thomas, Katz & Tek (1968) en las rocas
  apretadas. Se midió con gas y agua en laboratorio (tomada como 0,072 N/m) y se escala al reservorio por la tensión
  interfacial entre el petróleo y el agua: 0,025 N/m para petróleo y 0,050 N/m para gas por defecto, mezcladas por la
  parte del volumen que es gas (Schowalter 1979). En las celdas la saturación sigue a Brooks & Corey (1964),
  Pc = Pe·Sw*^(−1/λ) con λ 2, y la permeabilidad relativa del petróleo (S/(1 − Swi))².
* **Alturas de columna y ruptura del sello (trayectoria de flujo).** Un sello de presión de entrada Pe sostiene una
  columna de Pe/((ρw − ρ)·g) bajo la cresta de una trampa, ρ la densidad media de su petróleo. Cuando esa altura llega
  antes que el punto de derrame, la trampa queda limitada por su sello: el petróleo en contacto con el sello — primero
  el casquete de gas — se fuga por él y el petróleo líquido queda; cuando el punto de derrame llega antes, el líquido
  se derrama y el gas queda (Sales 1997). La permeabilidad del sello es la de su celda más apretada en la columna en
  ese momento.
* **Fallas.** En un punto de una falla la **razón de arcilla de falla** es la fracción de arcilla de las rocas que
  pasaron por él: la fracción volumétrica de arcilla de cada capa por su espesor dentro de una ventana tan alta como
  el salto, sobre el salto (Yielding, Needham & Freeman 1997). El modelo tiene la traza y un salto, no el plano de la
  falla, así que la ventana se centra en la profundidad del punto y se lee en las columnas de ambos lados. La presión
  de entrada de la roca de falla es FZP = 10^(SGR/27 − C) bar, C 0,5 por encima de 3,0 km de soterramiento, 0,25
  hasta 3,5 km y 0 más profundo (Bretan, Yielding & Jones 2003). Un enlace que cruza una falla cerrada se corta; en
  una falla sellante el petróleo solo pasa cuando su presión de flotación allí supera la FZP — en el techo de la
  conductora las trayectorias se detienen en la falla, un cierre contra la falla es una trampa, y derrama a través de
  la falla a la profundidad del collado más la columna que sostiene la FZP.
* **Percolación invasiva.** Las celdas de las columnas se enlazan una sobre otra y lado a lado con las celdas de la
  misma capa en las columnas vecinas. El petróleo de un grupo conectado está en reposo: su presión capilar a la
  profundidad z es C − Δρ·g·z, de modo que la siguiente celda en que entra es la de menor Pe + Δρ·g·z (Wilkinson 1984;
  Carruthers 2003): primero las someras y gruesas. Cada celda de un grupo guarda la saturación de su presión capilar
  (al menos una residual de 0,02, lo que retiene una trayectoria), así que un grupo bajo un sello se llena de arriba
  abajo. C sube hasta que el grupo contiene su petróleo. Lo que pasa un punto de derrame, rompe un sello o cruza una
  falla sigue como un grupo propio; lo que llega a la superficie de los sedimentos o a una conductora en el borde del
  modelo sale del modelo.
* **Flujo de Darcy.** Entre dos celdas F = T·kr(S)/μ·(Δρ·g·Δz + ΔPc + Δu): T la transmisibilidad k·A/d, μ la
  viscosidad del petróleo, Δu la diferencia de sobrepresión del agua, descontada la presión de entrada de una falla.
  Cada paso de migración se resuelve de forma implícita (método de Newton en las saturaciones, con el paso de tiempo
  cortado donde no converge) y la composición acompaña al volumen. El petróleo expulsado que una celda apretada no
  puede contener sube a las celdas de encima.
* **Híbrido.** Percolación en las celdas por encima de *conductora desde* (0,1 mD), Darcy en las demás: lo que Darcy
  trae a una conductora entra en su percolación en el mismo paso; un grupo que llega a una celda apretada se detiene
  en la presión de entrada de esa celda y su exceso entra en ella, donde Darcy lo mueve.
* **Dónde entra la carga.** En los métodos de celdas la expulsión de cada generadora entra en la celda de encima si
  esa celda es conductora, si no en la celda del techo de la generadora; cuenta desde la primera expulsión, antes o
  después del depósito de la conductora.
* **Acumulaciones de las celdas**: celdas conectadas con una saturación de petróleo de 0,1 o más; su petróleo pasa por
  flash a la presión y temperatura de la cresta, como en la conductora.
* **Biodegradación.** Una acumulación más fría que 80 °C pierde petróleo en su contacto agua–petróleo (su área): 10⁻⁴
  kg/m²/año a 40 °C y menos, nada a 80 °C y proporcionalmente entre ambos — los flujos de 10⁻⁴ a 10⁻³ kg/m²/año y el
  control por la temperatura de Larter et al. (2006). Un reservorio que estuvo alguna vez a 80 °C queda esterilizado y
  no se degrada más (Wilhelms et al. 2001). La pérdida lleva los componentes por su susceptibilidad — propano y
  n-butano primero, luego n-pentano, n-hexano, i-butano, el grupo C7–C14 y el etano, poco del C15+ y nada del metano
  (James & Burns 1984; Wenger et al. 2002).
* **Seguimiento y balance.** Cada mol lleva la generadora que lo expulsó; derrames, fugas, mezclas y degradación
  mueven todas las fuentes por igual. El balance por componente y por fuente cierra en cada paso.

## Qué se verificó

* **Presiones de entrada**: las dos leyes de Djaouti se unen en 0,00033 mD (unos 495 psi); la presión de entrada de
  un petróleo es 1,51 MPa en una lutita de 10⁻⁴ mD, 6,0 MPa en la halita (10⁻⁷ mD) y 0,1 kPa en la arenisca
  ILLUSTRATIVE. La envolvente de Bretan da 10^0,5 bar con SGR 27 % por encima de 3 km. Una ventana de 100 m sobre 40 m
  de lutita (arcilla 0,6) tiene un SGR de 24 %.
* **Capacidad del sello**: un domo que cierra 400 m bajo un sello de 0,3 MPa sostiene la columna Pe/(Δρ·g) dentro de
  2 %; el exceso se fuga, más rico en metano que lo que queda; sin el sello la columna es mayor y nada se fuga.
* **Fallas**: en un monoclinal cortado por una falla sellante las trayectorias se detienen en la falla, el bloque
  contra la falla se vuelve trampa y derrama a través de la falla, por debajo del collado; una falla cerrada no deja
  pasar nada.
* **Biodegradación**: la masa eliminada es el flujo × el factor de temperatura × el área × el tiempo, exactamente; el
  metano se conserva, el propano se va más deprisa que el C15+, el grado API baja; por encima de 80 °C, o apagada, no
  se pierde nada.
* **La sección ILLUSTRATIVE con ventana en la sal** (10 pasos):
  * trayectoria de flujo — dos acumulaciones: en T1 (cresta 3065 m, 23,5 Mt de petróleo de 38 °API, biodegradado a
    62 °C) y al este de la falla (cresta 3185 m, 14,8 Mt); 18,3 Mt biodegradados, 29,8 Mt fuera del modelo;
  * híbrido — la arenisca guarda la acumulación de T1 (cresta 3065 m, columna de 64 m, 37,9 Mt) y una pequeña al este
    de la falla; 274 Mt quedan en la generadora bajo la sal, donde el flujo de Darcy es lento;
  * Darcy — las mismas dos acumulaciones en la arenisca (23,4 y 17,2 Mt);
  * percolación invasiva — la generadora, tratada solo por su presión de entrada, lleva el petróleo buzamiento arriba
    dentro de sí misma bajo la sal (373 Mt allí); nada llega a la arenisca por la ventana;
  * cada método cierra su masa a 10⁻¹⁵ en cada paso.
* **El modelo 3D ILLUSTRATIVE** (sal continua): el método híbrido mantiene todo el petróleo bajo la sal.

## Desde un script

```python
s = prj.migration_example_model()                          # ILLUSTRATIVE, con la ventana en la sal y la falla
for method in ("flowpath", "hybrid", "darcy"):
    s.set_migration(method=method, steps=8)
    print(method, {k: round(v / 1e9, 2) for k, v in s.mass_balance().items() if k != "error"})
    for a in s.accumulations():
        print("  ", a["id"], a.get("layer", ""), round(a["crest_m"]), round(a["column_m"]), a["limit"], a["bio"])
s.set_fault("ILLUSTRATIVE fault (migration)", mode="closed")
s.write_plot("cells.pdf", kind="migration_cells")
s.write_plot("balance.pdf", kind="migration_balance")
print(s.mass_balance(by="component"))
print(prj.entry_pressure(1e-4), prj.fault_entry_pressure(30.0, 2500.0))
```

## Límites y problemas comunes

* Las celdas son las del modelo: la percolación a esa resolución llena una celda de la conductora a lo largo de su
  trayectoria, y un sello delgado o un cierre pequeño dentro de una celda no se ve; refine las celdas (``cell_m`` del
  historial) para tener detalle.
* La percolación invasiva no conoce el tiempo: una generadora apretada con presión de entrada uniforme se comporta
  como conductora. El método híbrido deja que el flujo de Darcy retenga el petróleo en las rocas apretadas el tiempo
  que de verdad lleva.
* El petróleo se mueve como una fase en las celdas (densidad y tensión interfacial del flash del paso); la trayectoria
  de flujo separa petróleo y gas en sus trampas.
* Una densidad y una viscosidad por paso para todo el petróleo de las celdas; la capacidad del sello usa la densidad
  media de la trampa.
* Las fallas tienen traza y salto, no plano; la ventana de la arcilla de falla se centra en el punto. La
  permeabilidad de la falla es la de las rocas de ambos lados (solo la presión de entrada es de la falla).
* El flujo de la biodegradación, su forma con la temperatura y las susceptibilidades de los componentes son
  hipótesis tomadas de la literatura; la metanogénesis y el lavado por agua no se modelan.
* Los bordes del modelo están abiertos solo a las conductoras; una estructura que sigue más allá de ellos no se ve.

## Cobertura

COVERAGE PMG3 (percolación invasiva), PMG4 (flujo de Darcy), PMG5 (híbrido), PMG6 (fallas en la migración), PMG7
(alturas de columna y ruptura del sello), PMG8 (biodegradación por componente), PME7 (seguimiento de las generadoras)
y las propiedades de falla de PMA7 — RockFace Tempo 2.9.0.
