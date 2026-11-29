# RockFace Terra: el modelo 3D con incertidumbre

## Para qué sirve

El modelo geológico (*RockFace Terra: terreno, modelo 3D y movimiento de tierras*) da una sola respuesta: un conjunto
de superficies por los sondeos. Entre los sondeos nadie conoce el terreno tan bien, y esta página dice cuánto. Terra
hace muchos modelos igualmente probables, todos fieles a los sondeos, y de ellos obtiene:

* la **probabilidad** de cada unidad en cada punto, la **unidad más probable** y cuán segura es;
* el **P10, el P50 y el P90** de cada contacto, del volumen de cada unidad y del corte de cada unidad en el movimiento
  de tierras;
* **mapas** de probabilidad a una profundidad, **secciones** de probabilidad a lo largo de una línea, un **sondeo
  virtual** con la probabilidad de cada unidad con la profundidad;
* el volumen de probabilidad para visores 3D (**VTK**) y los **modelos P10, P50 y P90** en DXF, IFC, LandXML u OBJ.

El P10 es el valor con una posibilidad entre diez de ser menor; el P90, el valor con una posibilidad entre diez de ser
mayor.

## Antes de empezar

* Un modelo geológico que se pueda construir (**Modelo 3D → Modelo geológico → Construir el modelo**): sondeos con
  capas y unidades, el terreno, las fallas si las hay. La simulación usa los mismos ajustes (capas que siguen el
  terreno u horizontales, límites, fondo, fallas, erosión, deslizamientos).
* O una **sección de perfiles** (*RockFace Terra: secciones de perfiles*): la litología, las zonas, los topes con
  nombre o la correlación explicada se vuelven las unidades. Cada contacto queda en su posición verdadera: un sondeo
  desviado pone sus contactos a lo largo de su trayectoria, no bajo la boca.
* Cuantos más sondeos, mejores variogramas: con menos de doce sondeos, la unidad recibe un variograma por defecto (el
  alcance la mitad del tamaño de la obra).

## Paso a paso

1. **Modelo 3D → Incertidumbre**.
2. Elija el **Método**:
   * **Superficies (gaussianas)**, el de por defecto para terreno en capas: el espesor de cada unidad (o la cota de
     cada contacto, cuando las capas del modelo son horizontales) varía entre los sondeos como un campo aleatorio; el
     orden de las unidades se mantiene en todos los modelos.
   * **Indicadores (SIS)**: terreno sin un orden claro de unidades, como rellenos o suelos mezclados.
   * **Multipunto (MPS)**: las unidades copiadas de los patrones de una imagen de entrenamiento, aquí el modelo
     determinístico.
3. Elija los **Datos**: las capas de los sondeos, o una de las secciones de perfiles de la obra.
4. **Realizaciones** (40 es un buen comienzo; más dan probabilidades más suaves), **Semilla** (la misma semilla da los
   mismos modelos), **Error de los contactos** (cuán lejos puede estar un contacto descrito del verdadero, 5 cm por
   defecto), **Tendencia** (automática, constante o un plano) y, para los métodos de vóxeles, la **Altura del vóxel**.
5. **Simular**. La tabla de arriba lista las variables: cuántos sondeos dan un valor, cuántos dicen "como máximo" (la
   unidad no existe allí) o "como mínimo" (el sondeo terminó dentro de ella), la tendencia y el variograma ajustado —
   modelo, alcance, meseta, pepita y, cuando los datos la muestran, la dirección y la razón de la anisotropía. La
   segunda tabla da el P10, el P50 y el P90 del volumen de cada unidad, junto al del modelo determinístico.
6. **Mapa**: la unidad más probable a una profundidad bajo el terreno (más clara donde es menos segura), la
   probabilidad de una unidad, o cuán incierto es el techo de una unidad (P90 − P10, en metros).
7. **Sección de probabilidad**: una línea en las coordenadas de la obra (x y; x y …). Cada celda toma el color de su
   unidad más probable, más clara donde es menos segura; el P50 de cada contacto es una línea entre el P10 y el P90 a
   trazos. Elija *La probabilidad de una unidad* en la lista del mapa para dibujar solo esa unidad.
8. **Sondeo virtual**: x e y; la tabla lista, cada medio metro, la probabilidad de cada unidad.
9. **Movimiento de tierras P10/P50/P90**: las etapas de la pestaña *Movimiento de tierras*; el corte de cada unidad
   en cada etapa. El corte y el relleno totales no cambian entre los modelos (el terreno es conocido); cambia solo
   cuánto de cada unidad se excava.
10. Archivos: **Guardar la hoja…** (PDF, DXF, SVG, PNG), **Volumen de probabilidad (VTK)…**, **Modelo…** (P10, P50 o
    P90 en IFC, DXF, LandXML u OBJ) y **Tabla (CSV)…**.

**El mapa potenciométrico por kriging**: en **Pozos → Mapa potenciométrico**, elija **Kriging** como interpolación;
**Mostrar → El mapa de error** dibuja la desviación estándar del kriging en lugar de las cargas. La leyenda da el
variograma, la tendencia y la validación cruzada.

**Secciones de perfiles**: **Proponer (correlación)…** ejecuta la correlación explicada en los sondeos de la sección y
muestra la unidad y la confianza de cada capa; **Conectar por estas unidades** conecta la sección por ellas, los
enlaces menos seguros a trazos y con su valor. Las unidades de la sección pueden entonces alimentar el modelo 3D.

## Cómo funciona

* **Superficies**: cada variable es un campo aleatorio gaussiano con un variograma ajustado a los sondeos por mínimos
  cuadrados ponderados (Cressie 1985), la anisotropía elegida por validación cruzada dejando uno fuera. Los campos no
  condicionados salen del método espectral sobre una inmersión circulante de la covarianza (Dietrich & Newsam 1997) y
  se condicionan a los sondeos por kriging de los residuos (Journel & Huijbregts 1978). El espesor es la parte
  positiva del campo, así que una unidad ausente en un sondeo es el dato "campo ≤ 0" y un sondeo que terminó dentro de
  una unidad dice "como mínimo lo perforado"; esos límites se sortean por muestreo de Gibbs de la gaussiana truncada
  (Freulon & de Fouquet 1993), y la tendencia y el variograma se ajustan de nuevo con ellos. Cada modelo respeta los
  sondeos dentro del error de los contactos.
* **Indicadores**: simulación secuencial de indicadores (Journel & Alabert 1989; Deutsch & Journel 1998) en una malla
  de vóxeles que sigue el terreno, kriging simple alrededor de la proporción de cada unidad a cada profundidad en los
  sondeos (la curva de proporción vertical), un variograma con el alcance vertical ajustado a lo largo de los sondeos
  y el horizontal entre ellos.
* **MPS**: muestreo directo (Mariethoz, Renard & Straubhaar 2010), el método de la generación de imágenes de RockFace
  MC, con el modelo determinístico como imagen de entrenamiento y los sondeos mantenidos.
* Los métodos de vóxeles recorren la malla de la más gruesa a la más fina (Tran 1994) y en pequeños lotes sorteados
  juntos, así que un modelo de algunos cientos de miles de vóxeles tarda segundos.
* **Kriging de las cargas**: kriging ordinario o con deriva lineal (Matheron 1969), elegido por una prueba F; la
  meseta ajustada para que los errores de la validación cruzada coincidan con la varianza del kriging.
* **Correlación explicada** para las secciones de perfiles: el alineamiento de secuencias de la 1.14.0 (*RockFace
  Terra: correlación explicada*).

## Qué se comprobó

En la obra sintética ILUSTRATIVA, cuyo terreno verdadero se conoce, en 3.000 puntos sorteados:

| Comprobación | Superficies | Indicadores | MPS | Modelo determinístico |
|---|---|---|---|---|
| La unidad más probable es la verdadera | 94 % | 86 % | 88 % | 90 % |
| Puntuación de Brier (0 es perfecto) | 0,08 | 0,20 | 0,19 | 0,20 |
| Puntos dados como 70–90 % seguros que aciertan | 86 % | 74 % | 62 % | — |

* **Contactos**: el P10–P90 del techo de cada unidad contuvo la verdad en el 88 al 95 % de los puntos (80 % esperado);
  el P50 quedó a 2 a 8 cm de la verdad donde el modelo determinístico quedó a 4 a 36 cm.
* **Volúmenes**: los volúmenes verdaderos de cuatro de los cinco suelos cayeron entre el P10 y el P90; el quinto, el
  más espeso, quedó 0,3 % por encima de su P90.
* **Movimiento de tierras**: en 24 plataformas cortadas en dos obras sintéticas, el P10–P90 del corte de cada unidad
  contuvo la verdad en el 71 al 74 % de los casos, y a menos del 3 % de ella en el 96 %; el P50 erró el corte
  verdadero en un 7 a 11 %, el modelo determinístico en un 17 a 23 %.
* **Cargas**: en 5 obras × 4 campañas, el kriging quedó tan cerca de las cargas verdaderas como la interpolación lineal
  (RMSE de 0,18 m) y más cerca que la distancia inversa (0,32 m); la carga verdadera quedó a menos de 1,645
  desviaciones estándar del kriging en el 86 % de los puntos (90 % esperado).
* En todos los modelos se respetan los sondeos: sin el error de los contactos, el desajuste mediano en un sondeo es de
  menos de 1 cm.

## Desde un script

```python
s = prj.terra_example()
s.set_geostat(method="surfaces", realizations=40, seed=1)
R = s.simulate_model()
for v in s.model_uncertainty(R)["volumes"]:
    print(v["unit"], round(v["p10"]), round(v["p50"]), round(v["p90"]), "model", round(v["model"]))
x, y = R.ctx["used"][0]["x"] + 40, R.ctx["used"][0]["y"] + 25
for row in s.probability_hole(x, y, dz=1.0, realizations=R)[:6]:
    print(row["depth"], row["unit"], row["p"])
e = s.earthwork_quantiles(R)
s.write_probability_vtk("probability.vtk", realizations=R)
s.export_quantile_model("model_P90.ifc", 0.9, realizations=R)
b = s.geomodel()["bounds"]
axis = [(b[0], (b[1] + b[3]) / 2), (b[2], (b[1] + b[3]) / 2)]
s.uncertainty_sheet("section.pdf", axis=axis, realizations=R)
s.uncertainty_sheet("AL.pdf", kind="plan", what="probability", unit="AL", depth=2.0, realizations=R)
pm = s.potentiometric("ILL C1 2026-01", method="kriging")
print(pm["vario"]["model"], pm["drift"], round(pm["cv"]["msse"], 2))
s.potentiometric_map("ILL C1 2026-01", "error.pdf", method="kriging", what="error")
s.new_log_section("ILLUSTRATIVE A–A'", ["SP-01", "SP-02", "SP-03", "SP-04", "SP-05"])
res = s.propose_log_connections("ILLUSTRATIVE A–A'")
s.accept_log_connections("ILLUSTRATIVE A–A'", res)
R2 = s.simulate_model(source="section:ILLUSTRATIVE A–A'", realizations=20)
```

`rf.terra_geostat` tiene las piezas (`fit`, `krige`, `cross_validate`, `FieldMaker`, `Realizations`), y `rf.krige` y
`rf.fit_variogram` funcionan con cualquier punto (x, y, valor).

## Límites y problemas comunes

* Los modelos conocen el terreno solo por los sondeos: una lente o un canal entre sondeos recibe alguna posibilidad
  en cada hueco, más de la que le daría un geólogo que conoce el depósito. Lea el P10–P90 como la dispersión que los
  sondeos permiten, no como una garantía.
* Con el modelo determinístico como imagen de entrenamiento, el MPS queda cerca de ese modelo y demasiado seguro;
  úselo para ver los patrones del modelo respetando los sondeos, y las superficies para la incertidumbre.
* Los indicadores difuminan las capas finas en sus vecinas; úselos donde las unidades no tienen un orden claro.
* El terreno se toma como conocido: su propia incertidumbre no se simula.
* Los métodos de vóxeles no tienen contactos, así que no dan los modelos P10/P50/P90 ni la dispersión de un contacto.
* El kriging de las cargas necesita al menos tres pozos; con menos de doce, el variograma es el de por defecto,
  ajustado por la validación cruzada.

## Cobertura

Innovación TI5 de Terra — RockFace Terra 1.22.0.
