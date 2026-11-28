# RockFace Terra: qué tan segura es cada medición

## Para qué sirve

Todo número de un sondeo tiene un error, y toda línea entre dos sondeos es una suposición. Esta pestaña muestra ambos:

* el **intervalo de cada medición**: el N de cada SPT, la recuperación, las fracturas por metro y el RQD de cada
  maniobra, y las fracturas por metro y la clase F de cada intervalo de roca;
* el **rango probable de cada contacto**: dónde puede estar realmente la base de cada capa;
* la **probabilidad de cada unidad** en cada punto de una sección geológica, en lugar de una sola línea: la unidad
  más probable, qué tan segura es, y el P10, el P50 y el P90 de cada contacto.

Los intervalos se comprobaron en un sitio inventado cuya verdad se conoce: los intervalos del 90 % contienen el valor
verdadero en cerca del 90 % de los casos.

## Antes de empezar

Un sitio con sondeos: SPT y sus capas para los intervalos, maniobras con sus trozos para la roca, y una sección
geológica (la pestaña **Secciones**) para la probabilidad a lo largo de ella.

## Paso a paso

1. Abra la pestaña **Incertidumbre**. En **Ajustes del sitio** elija:
   * **Nivel**: 80, 90, 95 o 99 % (90 % por defecto);
   * **COV del SPT**: el error del ensayo como coeficiente de variación (0,15 por defecto);
   * **Contacto ±**: la precisión con que se conoce la profundidad descrita de un contacto (0,10 m por defecto);
   * **Contactos según**: *las muestras* (el contacto está entre las muestras que lo rodean), *el perfil* (la
     profundidad descrita ± la precisión) o *automático* (las muestras donde hubo SPT, el perfil debajo);
   * **Tolerancia de maniobra**: el error de lectura de la maniobra y de la longitud recuperada (2 cm por defecto);
   * **Realizaciones** de la sección (200 por defecto).

   Haga clic en **Aplicar**. Los ajustes se guardan con el sitio.
2. **Sondeos**: elija un sondeo. Cuatro tablas muestran el SPT, las maniobras, los intervalos de roca y los contactos
   con sus intervalos. **Hoja de intervalos…** escribe una hoja (PDF o DXF) con las barras del N, los intervalos del
   RQD y los contactos; **CSV de intervalos…** escribe las cuatro tablas.
3. **Sección**: elija una sección y haga clic en **Calcular**. La figura muestra la unidad más probable en cada punto,
   más clara donde es menos segura, el P50 de cada contacto como línea y el P10 y el P90 a trazos. Elija una unidad en
   la lista de al lado para ver solo su probabilidad.
4. **Hoja de probabilidad…** escribe la hoja (A3, PDF o DXF); **CSV de probabilidad…** escribe, para cada punto de la
   malla, la probabilidad de cada unidad y la más probable.

## Cómo funciona

* **SPT**: el conteo se redondea a un golpe (±½) y el propio ensayo yerra por un factor log-normal con el COV
  elegido. El rechazo da solo un límite inferior; la penetración por el peso propio, un límite superior.
* **Fracturas por metro**: los trozos de la maniobra menos uno, como el conteo de un proceso de Poisson, con el
  intervalo de Jeffreys. La **clase F** se lee en ambos extremos.
* **RQD**: el RQD esperado de una roca con las fracturas de los dos extremos de ese intervalo, con la recuperación de
  la maniobra (simulado; en una maniobra completa concuerda con la fórmula de Priest y Hudson). El RQD medido en una
  maniobra puede quedar fuera: el intervalo es de la roca, no de ese testigo.
* **Recuperación**: la longitud recuperada y la de la maniobra, cada una ± la tolerancia.
* **Contactos**: entre las muestras que los rodean (cualquier punto entre ellas, más la precisión), o la profundidad
  descrita ± la precisión.
* **La sección**: en cada sondeo el contacto se sortea en su rango; entre sondeos vaga como un puente browniano cuya
  dispersión por metro se estima de los propios sondeos; los sondeos proyectados llevan el error de su distancia. Los
  contactos nunca se cruzan. Cada realización asigna una unidad a cada punto de la malla; su fracción es la
  probabilidad. La misma semilla da el mismo resultado.

## Desde un script

```python
s = prj.terra_example()
s.set_uncertainty(level=0.90, spt_cov=0.15, contact_method="auto")
s.spt_intervals("SP-03")              # [{top_m, report, n, low, high, kind}]
s.run_intervals("SM-01")              # recuperación, fracturas por metro y RQD con sus intervalos
s.rock_interval_ranges("SM-01")       # fracturas por metro y clase F
s.contact_ranges("SP-03")             # [{upper, lower, depth, low, high, method}]
sec = s.sections()[0]["name"]
r = s.section_probability(sec)     # prob (unidades, distancia, cota), best, p_best, quantiles
s.write_section_probability(sec, "probabilidad.pdf", unit="SR")
s.write_hole_intervals("SM-01", "SM-01_intervalos.pdf")
rf.terra_uncertainty.rate_interval(8, 1.5, 0.90)      # el intervalo de Jeffreys de 8 fracturas en 1,5 m
```

## Límites y problemas comunes

* Los intervalos dependen de los errores supuestos. Ajuste el COV, la precisión y la tolerancia a los de su equipo y
  sus equipos.
* Entre sondeos lejanos la sección es honestamente incierta. Una franja clara quiere decir *no lo sabemos*, no un
  error.
* La dispersión entre sondeos se estima de los sondeos de la sección; con solo dos usa un valor modesto. Indique la
  suya en un script (`bridge=`).
* Una unidad que falta en todos los sondeos de una sección no aparece en ella.

## Cobertura

Innovación TI1 de Terra — RockFace Terra 1.13.0.
