# RockFace Tempo: de la lámina a la cuenca

## Para qué sirve

Un modelo de cuenca predice cómo deberían estar las rocas hoy: cuán compactadas, cuán cementadas, cuán calientes
estuvieron y cuándo. El petrógrafo tiene la respuesta en las láminas. La pestaña **Láminas delgadas** pone las dos
lado a lado y deja que las láminas calibren el modelo:

* **Compactación y cementación** — el volumen intergranular (IGV) y el cemento de cuarzo de las descripciones de
  RockFace Petro, y las porosidades de tapón, junto a la porosidad mecánica, el cemento y la porosidad del modelo a
  las profundidades de las muestras; la compactación y la cementación de cuarzo de la arenisca ajustadas a ellos.
* **Cementos datados como paleotemperaturas** — un cemento datado por U-Pb en RockFace Atlas, con su temperatura de
  inclusiones fluidas o de isótopos agrupados, es un punto de temperatura a una edad; sin temperatura, el régimen de
  la fase en la secuencia paragenética lo acota. Los puntos entran en la calibración térmica.
* **La muestra en el tiempo** — su temperatura, su porosidad y su cemento desde el depósito, las fases datadas en ese
  camino y la secuencia paragenética de la muestra puesta en el tiempo de su historia de soterramiento.

## Antes de empezar

* Un **modelo 1D en un pozo** que se ejecute (*RockFace Tempo: la historia de soterramiento* y las páginas
  siguientes).
* **Muestras de ese pozo con profundidad** (tope, base, profundidad corregida o ajustada) y sus descripciones en
  RockFace Petro: la composición con la porosidad intergranular y los cementos (contados o estimados), el tamaño de
  grano en la descripción microscópica, las relaciones y los regímenes paragenéticos (*Diagénesis: ambientes,
  secuencia paragenética y grafo de conocimiento*).
* Opcional: la porosidad de tapón (**Análisis → Petrofísica convencional**); las inclusiones fluidas de los
  cementos, análisis puntuales en RockFace Atlas con su Th y el mineral huésped (*Análisis puntuales: geoquímica,
  datación e inclusiones fluidas*); **Isótopos agrupados** (Δ47) con la **Fase medida** (*Análisis y solicitudes de
  análisis*) o como punto con un valor Δ47; las edades U-Pb de los cementos guardadas en RockFace Atlas (*Datación
  U-Pb en el diagrama de Tera-Wasserburg*).
* ¿Aún sin muestras? **Cuenca ILUSTRATIVA** en la barra de herramientas y luego **Láminas ILUSTRATIVAS** en esta
  pestaña: ocho muestras inventadas del pozo ILLUSTRATIVE-T1, tomadas de una verdad conocida, con dos cementos datados.

## Paso a paso

1. Pestaña **Láminas delgadas**, **Modelo**: un modelo 1D en un pozo. La tabla lista las muestras del pozo por
   profundidad: MD y TVDSS, la capa, el IGV, el cemento de cuarzo y la porosidad de las láminas (% de la roca) junto a
   los del modelo.
2. **Fases datadas** lista cada edad guardada de una fase de esas muestras: la edad con su 1σ, la temperatura con su
   1σ (o una cota, ≤ 70 o ≥ 70 °C), de dónde viene la temperatura y la temperatura de la muestra en el modelo a esa
   edad.
3. **Usar en la calibración** escribe las filas de las láminas — IGV, cemento de cuarzo y porosidad de las muestras en
   arenisca, las paleotemperaturas — en la tabla de calibración del modelo. Escritas de nuevo, reemplazan las
   anteriores; las filas escritas a mano se mantienen. **Temperatura y madurez → Calibrar el flujo de calor** e
   **Incertidumbre y riesgo → Calibración** pasan a usarlas.
4. **Ajustar compactación**, **Ajustar cementación** o **Ajustar ambas**: el coeficiente de Athy de la arenisca
   ajustado a los IGV; su fracción recubierta y la temperatura a la que empieza el cemento de cuarzo ajustadas a los
   cementos, con la fracción de cuarzo y el tamaño de grano medidos en las láminas. La tabla y los gráficos muestran el
   modelo ajustado; nada se guarda.
5. **Adoptar en el modelo** escribe el ajuste en el modelo (la litología de la biblioteca no cambia); **Quitar el
   ajuste** vuelve a la biblioteca.
6. Los gráficos: **Láminas según la profundidad**, **Compactación y cementación (COPL–CEPL)**, **Una muestra en el
   tiempo** y **Secuencia paragenética en el tiempo** (elija la muestra al lado). **CSV…** escribe la tabla.

## Cómo funciona

* **Lo que da una lámina.** Las medias de las descripciones de cada muestra: IGV = porosidad intergranular + cemento
  intergranular + matriz deposicional (Paxton et al. 2002); COPL y CEPL, la porosidad perdida por compactación y por
  cementación con porosidad inicial de 40 % (Lundegard 1992); el cemento de cuarzo (crecimientos y cuarzo que rellena
  poros); la fracción de cuarzo del armazón; el tamaño de grano (la primera moda, si no el medio de su clase).
* **Lo que da el modelo.** La porosidad mecánica de la celda que contiene la muestra (el espacio poroso antes del
  cemento: el IGV del modelo), su cemento de cuarzo (Walderhaug 1996: precipitación sobre el cuarzo detrítico por
  encima de una temperatura de inicio, a una tasa que crece diez veces cada 45 °C) y su porosidad.
* **Ajustes.** Compactación: un factor sobre el coeficiente de Athy c de la litología (φ = φ0·exp(−c·z), Sclater &
  Christie 1980) que hace mínimo el desajuste cuadrático a los IGV. Cementación: la fracción recubierta de la
  superficie del cuarzo y la temperatura de inicio (70–80 °C en Walderhaug) que hacen mínimo el desajuste a los
  cementos de cuarzo, con la fracción de cuarzo y el tamaño de grano de las láminas. El resultado es el ajuste propio
  del modelo para la litología, aplicado donde el modelo la usa.
* **Paleotermómetros.** Inclusiones fluidas: la media de la temperatura de homogeneización Th de las inclusiones en
  un mineral huésped (las secundarias quedan fuera: son posteriores al huésped), un mínimo de la temperatura de
  atrapamiento y cercana a ella para las aguas saturadas en gas de la mayoría de los cementos diagenéticos (Goldstein &
  Reynolds 1994); su incertidumbre es la dispersión de las inclusiones, al menos 5 °C. Isótopos agrupados: la
  temperatura dada, o la de Δ47 por Δ47 = 0,0391·10⁶/T² + 0,154 (T en K, I-CDES; Anderson et al. 2021), 8 °C. Una
  medida se une a una fase datada cuando está en ese mineral (o no nombra ninguno).
* **Una temperatura a una edad.** El modelo sigue hacia atrás, por el soterramiento, la celda que contiene la muestra
  hoy y toma su temperatura a la edad; la incertidumbre de la edad pasa por la tasa de calentamiento de esa celda
  (σ² = σT² + (dT/dt·σedad)²). Sin temperatura, una fase marcada eodiagenética debe haberse formado por debajo de unos
  70 °C y una mesodiagenética por encima (Morad, Ketzer & De Ros 2000) — una cota con holgura de 10 °C.
* **Controles.** Una fase datada más antigua que su roca, una fase formada fuera de las temperaturas de su régimen más
  allá de la holgura, una paleotemperatura a más de 2σ del modelo, dos fases datadas en el orden opuesto al de la
  secuencia.

## Qué se verificó

* **El termómetro**: Δ47 = 0,5939 ‰ a 25 °C, y temperatura → Δ47 → temperatura exactamente.
* **Los puntos de paleotemperatura**: un punto a la temperatura de la propia celda en el modelo no tiene residuo;
  10 °C fuera con σ = 5 °C da un residuo normalizado de 2; una cota cumplida no tiene residuo; una edad con
  incertidumbre ensancha σ por la tasa de calentamiento; una celda aún no depositada a la edad no da valor.
* **El ajuste**: un coeficiente de Athy mayor baja la porosidad mecánica de la arenisca y deja igual la lutita de
  encima; una temperatura de inicio menor pone cemento de cuarzo donde no había; la biblioteca no cambia.
* **Láminas ILUSTRATIVAS** (la verdad: c de la arenisca × 1,35, cuarzo sin recubrimiento de 0,10 mm, cemento desde
  65 °C; dos cementos datados en 85 y 4 Ma): los IGV leídos de vuelta dentro de medio por ciento y los cementos
  dentro de un punto contado (0,33 %); fracción de cuarzo 0,78 y tamaño de grano 0,105 mm; las edades U-Pb
  86,0 ± 2,0 Ma y 3,98 ± 0,10 Ma (2σ); antes de cualquier ajuste el modelo queda 4,3 % por encima de los IGV y no
  tiene cemento. **Ajustar ambas** (69 ejecuciones, menos de un minuto): c 0,27 → 0,369 1/km (× 1,37), inicio
  62,7 °C, fracción recubierta 0,0; los IGV entonces con RMS de 1,2 % y los cementos de 0,1 %.
* **El flujo de calor solo por los cementos datados**: con el flujo de calor puesto en 0,8 del modelo, las cinco
  paleotemperaturas lo devuelven a 0,998.
* **La secuencia**: la calcita temprana antes del cuarzo, la calcita datada en unos 85 Ma, la muestra más profunda
  entrando en las temperaturas mesodiagenéticas a 3,0 Ma; ningún control acusado; una fase movida antes que su roca se acusa.

## Desde un script

```python
m = prj.tempo_example()                                    # ILUSTRATIVO
m.example_thin_sections()                                  # muestras ILUSTRATIVAS de su pozo
for s in m.thin_sections():
    print(s["name"], s["tvdss"], s["igv"], s["quartz_cement"], s["plug_porosity"])
print(m.dated_phases())
f = m.fit_thin_sections("both")
print(f["c_factor"], f["t_cement_after"], f["before"], f["after"])
m.adopt_lithology_adjust(f["adjust"])
m.use_thin_sections()                                      # las filas en la tabla de calibración
print(m.calibrate_heat_flow())
c = m.compare_thin_sections()
print(c.misfit(), c.checks())
m.thin_section_plot(c, "secuencia.pdf", "petro_sequence", sample="ILL-T1-08")
```

## Límites y problemas comunes

* El IGV se compara con la porosidad mecánica del modelo solo en areniscas de granos rígidos: granos dúctiles,
  pseudomatriz y cementos tempranos que separaron los granos lo hacen mayor de lo que haría la compactación sola;
  deje esas muestras fuera del ajuste (o ajuste una litología propia para ellas).
* El modelo conoce solo el cemento de cuarzo: los cementos carbonáticos, de arcilla y otros entran en el CEPL de las
  láminas, pero no en el del modelo.
* Una arenisca a la vez: las muestras en varias litologías se ajustan en un modelo por litología.
* El inicio de la cementación y la fracción recubierta apenas se distinguen cuando hay poco cemento; mire los cementos
  según la profundidad antes de confiar en ellos.
* Th es un mínimo de la temperatura de atrapamiento; con poco gas en el agua puede hacer falta corregir por la
  presión. Los 70 °C entre eo- y mesodiagénesis son un límite aproximado, usado como cota con holgura.

## Cobertura

COVERAGE TMI1 (de la lámina a la cuenca: la petrografía y los cementos datados de las muestras calibrando el modelo de
cuenca) — la primera de las innovaciones de RockFace Tempo, 2.12.0.
