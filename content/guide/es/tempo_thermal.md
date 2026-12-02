# RockFace Tempo: temperatura y madurez

## Para qué sirve

La **historia térmica** sigue la temperatura de cada capa de un modelo 1D desde su depósito hasta hoy y, con ella,
la **madurez** de su materia orgánica, medida por la reflectancia de vitrinita (%Ro). Responde cuándo una roca
generadora entró en la ventana de petróleo y dónde está hoy, y se contrasta con las temperaturas y reflectancias
medidas en el pozo. La pestaña **Temperatura y madurez** ofrece:

* el **flujo de calor** en la base de los sedimentos a lo largo del tiempo — por una tabla, por un **mapa** del
  proyecto leído en la ubicación del modelo o por el **modelo cortical de un rift** — y un factor que lo multiplica;
* la **temperatura de la interfaz sedimento–agua** a lo largo del tiempo;
* la **conducción** transitoria del calor por la columna que se compacta de la historia de soterramiento, con los
  **valores térmicos de las litologías**;
* la **reflectancia de vitrinita** por EASY%Ro, Basin%Ro, Easy%RoV, la reflectancia del **bitumen sólido** por
  Easy%RoB, o por un modelo de reacciones paralelas propio;
* los **datos de calibración** (temperaturas y reflectancias medidas) — escritos, leídos de un CSV o tomados de las
  **temperaturas públicas de pozos de Australia (OZTemp)** — el desajuste y la **calibración del flujo de calor**;
* los gráficos: la historia de soterramiento con **isotermas** o con las **ventanas de madurez**, la temperatura y
  la reflectancia de hoy contra la profundidad con las medidas, el flujo de calor en el tiempo, la temperatura y la
  madurez de un horizonte en el tiempo y la subsidencia con el modelo de rift.

## Antes de empezar

* Un modelo 1D con su historia de soterramiento (*RockFace Tempo: la historia de soterramiento*) — o la **cuenca
  ILUSTRATIVA**, cuyo modelo ya tiene un rift a 130 Ma, la temperatura de la interfaz en el tiempo y medidas
  ILUSTRATIVAS en ILLUSTRATIVE-T1.
* La pestaña **Litologías** muestra los valores térmicos de cada litología: la conductividad del sólido a 20 °C, su
  calor específico y su calor radiogénico. Las litologías del proyecto reciben los valores medidos; una litología sin
  ellos usa valores típicos y recibe un aviso.

## Paso a paso

1. Pestaña **Temperatura y madurez**: elija el **modelo**; su historia térmica se calcula al instante.
2. **Flujo de calor en la base de los sedimentos**, **Desde**:
   * **una tabla** — una fila por edad (Ma) con el flujo en mW/m²; una fila es una constante, varias una tendencia;
   * **el modelo cortical de un rift** — el **factor de estiramiento β**, la **edad del rift** y el **flujo de calor
     radiogénico de la corteza**; **Ajustar β a la subsidencia** halla el β cuya subsidencia reproduce mejor la
     subsidencia tectónica de la historia de soterramiento después del rift;
   * **un mapa del proyecto** — un grid de flujo de calor (mW/m²), leído en la ubicación del modelo.

   El **factor** multiplica el flujo elegido (1 lo deja como está).
3. **Temperatura de la interfaz sedimento–agua**: una fila por edad con °C (una constante es una fila).
4. **Datos de calibración**: una fila por medida — el **tipo** (temperatura o vitrinita), el **TVDSS** en metros,
   el **valor** y su **incertidumbre** (vacía: 5 °C para una temperatura, 10 % del valor para una reflectancia).
   **Importar CSV…** lee un archivo con las columnas kind, depth_m, value y, si se quiere, sigma y note. **OZTemp…**
   lee el archivo público de temperaturas de Geoscience Australia (vea *Temperaturas públicas de pozos* abajo),
   pregunta el pozo y añade sus temperaturas; las filas que añadió antes se reemplazan. Deje el puntero sobre una
   fila para ver de dónde vino.
5. **Modelo de reflectancia**: EASY%Ro, Basin%Ro, Easy%RoV o Easy%RoB (bitumen sólido); un modelo propio ingresado
   desde un script aparece como *La cinética propia del modelo*. Luego **Guardar y calcular**. El resumen da el flujo de calor y la temperatura de la interfaz de hoy, la temperatura y
   el %Ro de cada horizonte y, para cada tipo de medida, el número de puntos, la diferencia media (modelo menos
   medida) y su raíz media cuadrática.
6. **Calibrar el flujo de calor**, **por su factor** o **por la β del rift**: el valor que hace mínimo el desajuste
   se halla y se guarda; el resumen lo muestra antes y después.
7. Elija los **gráficos** en los dos paneles y **Guardar el gráfico…** (PDF, DXF, SVG o PNG). **Exportar las
   temperaturas (CSV)…** escribe el flujo de calor, la temperatura de la interfaz y la temperatura y el %Ro de cada
   horizonte en cada paso de tiempo.

## Cómo funciona

* **Conducción.** Las celdas de la historia de soterramiento se mueven y se compactan con el sedimento, así que el
  soterramiento lo llevan las propias celdas. En cada paso de tiempo la ecuación del calor se resuelve de forma
  implícita por la columna: cada celda intercambia calor con sus vecinas por la conductancia 1/(h₁/2k₁ + h₂/2k₂), la
  de arriba con la interfaz, y el flujo de calor entra por la celda de la base; se suma el calor radiogénico de las
  celdas. Una celda recién depositada empieza a la temperatura de la interfaz.
* **Propiedades de una celda.** El sólido y el agua se mezclan por la porosidad φ: la conductividad por la media
  geométrica ks^(1−φ)·kw^φ (agua 0,62 W/m/K), la capacidad calorífica por volumen y el calor radiogénico por las
  medias aritméticas (agua 4180 J/kg/K). La conductividad del sólido cambia con la temperatura según Sekiguchi
  (1984), que da el valor a 20 °C, baja los buenos conductores (y sube un poco los malos) al calentarse.
* **Valores térmicos de las litologías de fábrica**, cada uno con su fuente: conductividad de la lutita 1,5, la creta
  3,6, la arenisca 5,0, la halita 6,5 y el basamento 3,1 W/m/K (Robertson 1988, USGS Open-File Report 88-441; Fuchs
  2013; AAPG Search and Discovery 98004; Norden & Förster 2006, AAPG Bulletin 90); calor específico del cuarzo, la
  calcita y la halita de Robie & Hemingway (1995, USGS Bulletin 2131); calor radiogénico de las formaciones de la
  Cuenca Danesa (Fuchs 2018, Geothermics 76). Son valores de partida: las medidas de la cuenca los sustituyen.
* **El rift** (McKenzie 1978, con la litosfera de Parsons & Sclater 1977): la litosfera se estira por β en la edad
  del rift y se enfría después; su flujo de calor es
  q(t) = (k·Tm/a)·[1 + 2·Σₙ (β/(nπ))·sin(nπ/β)·exp(−n²t/τ)], con a = 125 km, Tm = 1333 °C, k = 3,138 W/m/K y
  τ = a²/(π²κ) ≈ 63 Ma; antes del rift vale k·Tm/a = 33,5 mW/m². Se suma el flujo radiogénico de la corteza,
  dividido por β después del rift. El mismo modelo da la subsidencia: la subsidencia sin-rift y la subsidencia
  térmica E0·(β/π)·sin(π/β)·(1 − exp(−t/τ)), E0 ≈ 3,2 km (Allen & Allen 2013, cap. 3).
* **Reflectancia de vitrinita por EASY%Ro** (Sweeney & Burnham 1990): veinte reacciones paralelas de primer orden con
  A = 10¹³ s⁻¹ y energías de activación de 34 a 72 kcal/mol, cuyos pesos suman 0,85; la conversión F da
  %Ro = exp(−1,6 + 3,7·F), de 0,20 % (fresca) a 4,69 %. Un modelo propio (otro factor de frecuencia, energías, pesos
  y ley de Ro, con su fuente) se integra igual, desde un script.
* **Los otros modelos de reflectancia**, integrados igual:
  * **Basin%Ro** (Nielsen, Clausen & McGregor 2017, Basin Research 29 (Suppl. 1): 515–536, tabla 3), calibrado con
    reflectancias de pozos profundos y datos de laboratorio: A = exp(60,9856) por Ma (unos 9,7 × 10¹² s⁻¹), veinte
    energías de 34 a 72 kcal/mol cuyos pesos suman 0,9215, y %Ro = 0,2104·exp(3,7·F). Lee como EASY%Ro en el rango
    inmaduro y más bajo en la ventana de petróleo, hasta unos 0,35 %Ro, lo que lleva la ventana de petróleo más
    abajo.
  * **Easy%RoV** (Burnham 2019, Organic Geochemistry 131: 50–59, tabla 4), la recalibración de Burnham para la
    vitrinita: A = 2 × 10¹⁵ s⁻¹, diecinueve energías de 40 a 76 kcal/mol (pesos 0,91), %Ro = 0,223·exp(3,7·F);
    alcanza reflectancias más altas en la ventana de gas.
  * **Easy%RoB** (Burnham 2019, tabla 4), para la reflectancia del **bitumen sólido**: A = 2 × 10¹⁴ s⁻¹, dieciséis
    energías de 42 a 72 kcal/mol (pesos 1,00), %Ro = 0,150·exp(3,7·F). El bitumen sólido refleja menos que la
    vitrinita mientras es inmaduro y la alcanza en la ventana de petróleo; úselo cuando las medidas son de bitumen,
    en rocas sin vitrinita.
* **Temperaturas públicas de pozos (OZTemp).** El OZTemp Well Temperature Data de Geoscience Australia (Holgate &
  Gerner; https://pid.geoscience.gov.au/dataset/ga/70604; © Commonwealth of Australia (Geoscience Australia) 2010,
  publicado bajo la licencia Creative Commons Attribution 3.0 Australia, CC BY 3.0 AU) tiene unos 17 000 registros
  abiertos de temperatura y gradiente de unos 5500 pozos australianos. Descargue el ZIP de esa página y elija su
  `OZTemp_data.csv`. Cada temperatura se vuelve una fila de calibración: el TVDSS es la profundidad bajo el terreno o
  el fondo marino menos la elevación (negativa en el mar, el fondo marino); cuando esa profundidad falta, la
  profundidad perforada se toma de la mesa rotaria, menos la altura de la mesa y la lámina de agua, y la nota lo
  dice. La incertidumbre viene del tipo de medida: 2 °C para perfiles de temperatura, 3 °C para pruebas de formación
  y extrapolaciones de Horner, 5 °C para temperaturas de fondo de pozo declaradas corregidas y 8 °C para las no
  corregidas, que leen bajo; la nota de cada fila da el pozo y el método. El crédito de arriba acompaña cualquier uso
  de los datos.
* **Las ventanas** (Peters & Cassa 1994): inmaduro por debajo de 0,6 %Ro, petróleo temprano 0,6–0,65, pico del
  petróleo 0,65–0,9, petróleo tardío 0,9–1,35, gas por encima.
* **El desajuste y la calibración.** Cada medida se compara con el modelo de hoy a su profundidad; las temperaturas
  cuentan por su incertidumbre, las reflectancias en logaritmo por la suya, y el costo es la media de los cuadrados
  de los residuos normalizados. La calibración halla el factor (0,2–3) o la β (1–20) que lo hace mínimo.
* **Temperaturas de fondo de pozo.** Registradas poco después de perforar, son más frías que la roca; desde un
  script, `rf.tempo.thermal.horner(tiempos, temperaturas, circulación)` las extrapola por el gráfico de Horner
  (Dowdle & Cobb 1975) a la temperatura de la formación, que luego entra en los datos de calibración.

## Qué se comprobó

* **Conducción estacionaria** por una columna en capas con calor radiogénico frente a la solución exacta, la
  temperatura de superficie más la integral de q(z)/k(z) en la profundidad: al 0,02 °C.
* **Conducción transitoria** tras un cambio brusco de la temperatura de superficie frente a la solución de la
  función error de un semiespacio: a 0,3 °C después de 0,1 Ma.
* **EASY%Ro** frente a un solucionador de EDO adaptativo independiente de las mismas reacciones (a 0,0001 %Ro) y
  frente a la forma cerrada a temperatura constante; la ventana de petróleo (0,6 %Ro) cerca de 100 °C a 1,5 °C/Ma,
  como se espera.
* **Basin%Ro** contra las afirmaciones de su artículo, a 2,8 °C/Ma desde 20 °C: a menos de 0,015 %Ro de EASY%Ro por
  debajo de 0,44 %Ro, EASY%Ro hasta 0,35 %Ro más alto en la ventana de petróleo (el artículo: "hasta 0,35") y las
  curvas cruzándose cerca de 1,8 %Ro (el artículo: unos 1,7). Los pesos de Basin%Ro, Easy%RoV y Easy%RoB suman sus
  publicados 0,9215, 0,91 y 1,00.
* **OZTemp**: un extracto de cuatro pozos del archivo real (con su crédito) se lee en las pruebas: las profundidades
  en el mar se miden desde el fondo marino, cada fila tiene su incertidumbre y su nota, y una segunda importación
  reemplaza la primera.
* **El rift**: el flujo de calor antes del rift y mucho después vale 33,5 mW/m²; la subsidencia térmica es igual a
  su fórmula; una β de 2,7 se halla de vuelta desde su propia subsidencia.
* **La cuenca ILUSTRATIVA**: sus medidas se tomaron de un flujo de calor conocido (factor 1) con errores de 3 °C y
  6 %. Desviado al factor 0,7, la calibración lo devuelve a 1,03 y el desajuste baja unas cien veces; la
  reflectancia de cada horizonte nunca disminuye en el tiempo.
* **Lo que los datos no dicen**: las temperaturas y reflectancias de hoy restringen bien el flujo de calor reciente
  y poco el antiguo; en la cuenca ILUSTRATIVA, la β calibrada solo con ellas sale cerca de 1,8 cuando la verdad es
  2,0. Ajustar β a la subsidencia es una estimación independiente; en la cuenca ILUSTRATIVA, cuya lámina de agua se
  dibujó a mano y no por un rift, da 1,62 con un RMS de 650 m — un RMS grande dice que la subsidencia no es la de un
  rift simple, y entonces β debe venir de otras evidencias.

## Desde un script

```python
m = prj.tempo_example()                       # ILUSTRATIVO
m.set_thermal(heat_flow_mode="rift", rift={"beta": 2.0, "age_ma": 130.0, "q_crust": 25.0},
              swit=[[130, 25], [66, 8], [0, 4]])
th = m.thermal()
print(th.horizon("Top Salt")[1][-1])          # %Ro de Top Salt hoy
print(th.misfit()["by_kind"])                 # n, sesgo y RMS de cada tipo de medida
m.set_thermal(hf_scale=0.8)
print(m.calibrate_heat_flow())                # el factor antes y después, los desajustes
print(m.fit_rift())                           # β desde la subsidencia
m.write_plot("isotermas.pdf", kind="burial_temperature")
m.write_plot("madurez.svg", kind="maturity", lang="es")
m.write_thermal_csv("termica.csv")
print(prj.reflectance_models())               # easy, basin, easy_v, easy_b con sus fuentes
m.set_thermal(vr_model="basin")               # Basin%Ro (Nielsen et al. 2017)
print(prj.oztemp_wells("OZTemp_data.csv", near=(-38.4, 141.6, 50)))   # pozos a menos de 50 km
m.use_oztemp("OZTemp_data.csv", "Portland 10", uncorrected=False)    # sin las BHT no corregidas
```

## Límites y problemas comunes

* La historia es la de un punto (1D); la historia térmica a lo largo de una sección llega en la 2.6.0 y sobre mapas
  en la 2.7.0.
* El flujo de calor se da en la base de los sedimentos; el basamento de debajo no entra en la conducción, así que el
  efecto de manta de la sedimentación rápida actúa solo dentro de los sedimentos.
* La conductividad del agua y las capacidades caloríficas no cambian con la temperatura; la conductividad del
  sólido sí.
* Cuatro modelos de reflectancia vienen de fábrica; otros (como Easy%RoDL) entran como modelo propio, desde un
  script.
* Las temperaturas de fondo de pozo no corregidas de OZTemp leen bajo, y algunas de sus profundidades vienen de la
  mesa rotaria: deje fuera las no corregidas (desde un script, `uncorrected=False`) o corríjalas antes con el gráfico
  de Horner, y revise las profundidades de las filas cuya nota lo dice.
* Un punto de calibración por debajo de la celda más profunda o por encima del fondo marino queda fuera y se cuenta
  en un aviso.

## Cobertura

COVERAGE PMB2 (propiedades térmicas de las litologías), PMC3 (flujo de calor en el tiempo: constante, tendencias,
mapas), PMC4 (modelo cortical de un rift), PMC5 (temperatura de la interfaz sedimento–agua), PMC6 (conducción
transitoria), PMD1 (datos de calibración con estadística), PMD2 (EASY%Ro), PMD3 (otros modelos de vitrinita: Basin%Ro,
Easy%RoV, Easy%RoB y modelos introducidos por el usuario, 2.14.1), PMD4 (calibración del flujo de calor) — RockFace
Tempo 2.3.0 y 2.14.1.
