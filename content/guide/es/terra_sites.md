# RockFace Terra: obras, sondeos, capas y niveles de agua

## Para qué sirve

RockFace Terra guarda la investigación del subsuelo somero de una obra de un cliente: sondeos SPT, mixtos y
rotativos, sondeos a barrena y calicatas, pozos de monitoreo, piezómetros y pozos de vapor, y los puntos de ensayos de
campo — con la posición de cada sondeo, sus capas descritas, sus niveles de agua en la perforación y en cada campaña de
monitoreo, sus muestras y sus ensayos. El **mapa de los puntos** muestra la obra entera de una vez; cada **sondeo** se
abre con su registro y las preguntas que haría un revisor. Los sondeos pueden entrar en el registro de pozos de
RockFace Petro, para vincularles muestras, láminas, perfiles y trayectorias del resto de la suite.

## Antes de empezar

Un proyecto (Archivo → Nuevo proyecto en Petro, o cualquier archivo `.rockface`). Abra Terra desde Petro (Inicio →
Terra, Ctrl+Shift+T) o solo (`rockface terra proyecto.rockface`). Para aprender, el botón **Obra ILUSTRATIVA** añade
una obra inventada de verdad conocida: 20 sondeos SPT, 6 mixtos, 8 pozos de monitoreo y 2 piezómetros, con cuatro
campañas de niveles de agua.

## Paso a paso

1. **Nueva obra…**: el nombre, el cliente, la ubicación, las coordenadas (SIRGAS 2000 / huso UTM, EPSG 31978–31985
   para los husos 18S–25S, 31972–31976 para 18N–22N) y la referencia de cotas (local, Imbituba o arbitraria). **Obra…**
   la edita.
2. **Nuevo sondeo**: un sondeo SPT nuevo con el siguiente código libre (SP-01, SP-02…); cambie su tipo en la pestaña
   *Sondeo* (SP, SM, SR, ST, PI, PM, PZ, PMV, PP, CPT, DPT, DMT, PMT, VT) y su código si quiere. Escriba E y N (o
   impórtelos, vea *RockFace Terra: archivos, coordenadas y copias*), la cota del terreno, la profundidad final, la
   inclinación desde la vertical y el rumbo de un sondeo inclinado, las fechas y la situación (previsto, en ejecución,
   concluido, revisado). La latitud y la longitud debajo de los campos se calculan.
3. **Capas**: una fila por capa — techo y base (m debajo del terreno, a lo largo del sondeo), el material, la
   descripción, el origen (AT relleno, AL aluvión, TF terraza fluvial, CO coluvión, SR suelo residual, SAP saprolito y
   los demás códigos de la práctica brasileña), la textura predominante y la subordinada, el color, la compacidad o
   consistencia y la unidad de la sección.
4. **Niveles de agua**: una fila por lectura — la fecha (y la hora), el tipo (inicial en la perforación, final al fin
   del sondeo, estabilizado, monitoreo), la profundidad o *Seco*, medida desde el terreno o desde la boca de un tubo
   (con su altura sobre el terreno), la campaña y si el sondeo es artesiano (no surgente o surgente).
5. **Guardar el sondeo**. La línea al lado del botón lista lo que preguntaría un revisor: sin posición o cota, huecos o
   superposiciones entre capas, una capa o un nivel de agua debajo del fin del sondeo.
6. **Mapa de los puntos**: cada sondeo en su posición, un símbolo y un color por tipo (círculos para los sondeos,
   rombos para los mixtos y rotativos, un círculo cruzado para los pozos), su código al lado, el límite de la obra, la
   escala y el norte. Las casillas sobre el mapa muestran u ocultan cada tipo; la rueda acerca, arrastrar desplaza, un
   clic abre el sondeo.
7. **Al registro de pozos** convierte el sondeo en un pozo de RockFace Petro (llamado "obra sondeo"), con su latitud y
   longitud.

## Opciones

| Campo | Qué significa |
|---|---|
| Tipo | SP percusión (SPT), SM mixto, SR rotativo, ST barrena, PI calicata, PM pozo de monitoreo, PZ piezómetro, PMV pozo de monitoreo de vapor, PP pozo de producción; ensayos de campo CPT, DPT, DMT, PMT, VT |
| Situación | previsto, en ejecución, concluido, revisado |
| Inclinación | Grados desde la vertical (0 = vertical); la cota de una profundidad es terreno − profundidad·cos(inclinación) |
| Compacidad / consistencia | Las clases de la NBR 6484:2020, anexo A — arenas: suelta ≤ 4, poco compacta 5–8, medianamente compacta 9–18, compacta 19–40, muy compacta > 40; arcillas: muy blanda ≤ 2, blanda 3–5, media 6–10, firme 11–19, muy firme 20–30, dura > 30 |
| Desde | El terreno, o la boca del tubo con su altura sobre el terreno |
| Artesiano | No surgente (el nivel queda por encima de lo usual) o surgente (el agua sale: sin profundidad) |

## Cómo funciona

* Los registros siguen los grupos del formato brasileño de datos geotécnicos AGS4_BR (ABGE 301/2024): la obra es PROJ,
  un sondeo LOCA (y HORN para su inclinación), una capa GEOL, un nivel en la perforación WSTG, una lectura de
  monitoreo MOND, una muestra SAMP, un SPT ISPT — así lo escrito sale y vuelve sin pérdida.
* Las posiciones quedan como se escribieron (E, N y su código EPSG); latitud y longitud vienen de la proyección
  transversa de Mercator en el elipsoide GRS80 de SIRGAS 2000 por la serie de Krüger (Karney 2011), igual a la de la
  biblioteca PROJ a pocos nanómetros.
* La carga de una lectura es la cota del agua: la cota del terreno (más el tubo sobre él, cuando se lee desde el tubo)
  menos la profundidad, a lo largo del sondeo.
* Cada cambio va a la auditoría del proyecto (quién, cuándo, qué), como en el resto de RockFace; en el modo servidor
  los sondeos llevan versión, así no se sobrescribe un cambio hecho en otra estación.
* La obra ILUSTRATIVA (`rockface.synthetic.SyntheticSite`) es inventada: un terreno en el mar donde no se puede
  perforar, con relleno, una lente de arcilla orgánica blanda, un canal de arena, suelo residual, saprolito y gneis
  con una falla, y una carga que sube por encima del terreno en el valle. Sus golpes SPT vienen de correlaciones
  publicadas (Stroud 1974; Skempton 1986; Liao & Whitman 1986; Décourt 1989) y de los criterios de parada de la
  NBR 6484:2020 (5.2.4.2: 10 m con N ≥ 25, 8 m con N ≥ 30, 6 m con N ≥ 35); la misma semilla da la misma obra.

## Desde un script

```python
s = prj.new_terra_site("ILLUSTRATIVE site", client="ILLUSTRATIVE", epsg=31983)
s.add_hole("SP-01", "SP", lat=-23.55, lon=-46.63, ground_elevation_m=760.0, final_depth_m=8.45)
s.set_layers("SP-01", [{"top_m": 0, "base_m": 2.5, "material": "Argila", "origin": "AL", "texture": "clay"},
                       {"top_m": 2.5, "base_m": 8.45, "material": "Silte arenoso", "origin": "SR"}])
s.add_reading("SP-01", "2026-03-11", 2.2, kind="final")
s.add_reading("SP-01", "2026-04-15", 3.1, campaign="C1", reference="top_of_casing", reference_height_m=0.6)
s.check(), s.readings("SP-01"), s.position("SP-01"), s.summary()
s.link_well("SP-01")
ex = prj.terra_example(seed=11)            # la obra ILUSTRATIVA de verdad conocida
```

## Límites y problemas comunes

* Las verificaciones son preguntas, no rechazos: el registro de campo es del ingeniero.
* El boletín SPT, las maniobras de la rotativa, las cajas, las imágenes de sondeo, el dibujo constructivo de los pozos,
  el mapa piezométrico, las secciones y el modelo 3D llegan en las próximas versiones de Terra (1.6.0–1.11.0); esta
  versión ya guarda sus datos (ensayos, construcción) y los lee y escribe en los archivos de intercambio.
* Las coordenadas en SAD 69 o Córrego Alegre necesitan una transformación de datum: conviértalas antes a SIRGAS 2000.

## Cobertura

COVERAGE E1 (obras y tipos de sondeo), E12 (niveles de agua con tubo, seco, artesiano), E27 (mapa de los puntos), G1
(proyecto y sistema de coordenadas), G2 (obra por coordenadas), G5 (sondeos y pozos) — RockFace Terra 1.5.0.
