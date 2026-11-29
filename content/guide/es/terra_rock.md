# RockFace Terra: sondeos rotativos y mixtos

## Para qué sirve

Registrar la parte en roca de un sondeo: los **intervalos de ejecución** que lo hacen SP, SM o SR, las **maniobras**
con su recuperación y RQD, los **tramos de clasificación** con el fracturamiento, el IQR y las clases de alteración y
coherencia, las **discontinuidades**, las **fotografías de las cajas de testigos** y el **ensayo de pérdida de agua**
(Lugeon); luego imprimir el perfil SR o SM con todo eso junto al SPT.

## Antes de empezar

Un sondeo en una obra (vea *RockFace Terra: obras, sondeos, capas y niveles de agua*). Un sondeo SPT que llegó al
impenetrable puede seguir en roca: la revisión de la pestaña **SPT y perfil** lo pregunta.

## Paso a paso

1. Elija el sondeo y abra la pestaña **Roca**. Para seguir desde un impenetrable al SPT, haga clic en **Seguir en
   roca…** e indique la profundidad final: la ejecución pasa a percusión y luego rotativo, y el sondeo se vuelve SM.
2. **Maniobras**: escriba los intervalos de ejecución (percussion, wash, rotary, destructive, auger) y una fila por
   maniobra — de, a, longitud recuperada, las piezas en centímetros, el diámetro y la caja. La recuperación, su clase
   R1–R3 y el RQD aparecen mientras escribe. **Guardar intervalos y maniobras**.
3. **Clasificación**: una fila por tramo homogéneo de al menos 0,5 m con las fracturas contadas (y si fueron todas o
   solo las naturales). Fracturas por metro, F, IQR y Q se calculan; la columna *A/C sugeridos* propone una alteración
   y una coherencia — **Usar las sugerencias donde falten** las copia, y usted las corrige antes de **Guardar la
   clasificación**.
4. **Discontinuidades**: profundidad, tipo, buzamiento, dirección de buzamiento (testigos orientados), paredes D1–D5,
   relleno y su espesor, superficie. La clase del buzamiento H, SH, I o SV se escribe sola.
5. **Cajas**: agregue una fotografía por caja con su intervalo; **Fotografías en PDF…** imprime cuatro por hoja.
   **Leer las fotos (IA)…** lee en las fotografías la recuperación, los trozos, el RQD y las fracturas de las
   maniobras, para que usted los acepte (vea *IA en las cajas de testigos, las imágenes de pozo y los perfiles
   escaneados*).
6. **Pérdida de agua (Lugeon)**: la profundidad del obturador, el fondo del tramo ensayado, la altura del manómetro y
   el nivel de agua; luego la presión en el manómetro y el caudal de cada etapa. **Calcular** da las cargas efectivas,
   las pérdidas específicas, los valores en Lugeon, el comportamiento de las etapas, el valor adoptado, el K y la
   clase H1–H5; **Guardar el ensayo**.
7. En la pestaña **SPT y perfil**, **Perfil en PDF…** o **Perfil en DXF…** dibuja también las columnas del rotativo.

## Opciones

| Campo | Qué cambia |
|---|---|
| Contadas | Todas las fracturas, o solo las naturales (registrado con el tramo) |
| Tabla de F | La hoja estándar (F1 0–1, F2 2–5, F3 6–10, F4 11–20, F5 > 20 por metro) o las tablas de Camargo 1978, Silva 1977 e IPT 1997 (por script) |
| Fuente de una discontinuidad | core (la descripción) o televiewer (vea *RockFace Terra: la imagen de pozo*) |

## Cómo funciona

* **Recuperación** = recuperado ÷ perforado; R1 por encima de 95 %, R2 de 75 a 95 %, R3 por debajo de 75 %. Por
  debajo de 75 % no se calculan IQR ni fracturamiento (ABGE 109).
* **RQD** (Deere 1964) = las piezas de al menos 10 cm ÷ la maniobra; **IQR** = las mismas piezas ÷ el tramo de
  clasificación, las maniobras que lo cruzan contadas por su superposición; Q1 90–100, Q2 75–89, Q3 50–74, Q4 25–49,
  Q5 0–24.
* **Fracturamiento** = fracturas ÷ longitud, redondeado, en tramos de al menos 0,5 m.
* **Clases sugeridas**: buena recuperación, IQR ≥ 75 y hasta 5 fracturas por metro → A1/C1; IQR ≥ 50 y hasta 10 →
  A2/C2; en los demás casos, o con recuperación bajo 75 %, A3/C3. Son solo sugerencias.
* **Clases del buzamiento**: H bajo 10°, SH de 10 a 20°, I de 20 a 70°, SV desde 70° (tabla editable).
* **Sondeos inclinados**: cotas por profundidad × cos(inclinación); el perfil anota la inclinación y el rumbo; α y β
  de un testigo orientado dan el buzamiento y la dirección verdaderos.
* **Lugeon** (ABGE 108): Ce = H/10 + manómetro − pérdidas; PE = (Q/L)/Ce; 1 Lugeon = PE × 10; K ≈ 1,3·10⁻⁵ cm/s por
  Lugeon; H1 bajo 0,1, H2 hasta 1, H3 hasta 5, H4 hasta 10, H5 por encima. Comportamientos según Houlsby (1976):
  laminar, turbulento, dilatación, lavado, colmatación.

## Desde un script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.continue_in_rock("SP-04", 18.0)                          # "SM"
s.set_runs("SM-02", [{"top_m": 15.1, "base_m": 16.6, "recovered_m": 1.4, "pieces_cm": [12, 30, 8, 45, 25]}])
s.runs("SM-02")[0]["rqd"]
s.set_rock_intervals("SM-02", [{"top_m": 15.1, "base_m": 18.3, "fractures": 47, "alteration": "A3", "coherence": "C3"}])
s.rock_classes("SM-02")                                     # recuperación, per_m, f, iqr, q, sugerencias
s.set_lugeon("SM-02", 18.0, 21.0, [(1, 2), (3, 6), (6, 12), (3, 6), (1, 2)], water_depth_m=0.5)
rf.rqd(1.5, 1.45, [12, 8, 30, 25, 9, 40, 21]); rf.lugeon([(1, 2), (3, 6), (6, 12), (3, 6), (1, 2)], 3.0, 10.0)
```

## Límites y problemas comunes

* Las pérdidas de carga de una etapa del Lugeon se escriben (medidas o estimadas); RockFace no las estima.
* Una pieza de 9,9 cm no cuenta en el RQD y una de 10 cm sí: escriba las longitudes como se midieron.

## Cobertura

COVERAGE E8 (el código del sondeo por los intervalos de ejecución), E9 (recuperación, RQD, fracturamiento e IQR,
prorrateando las maniobras), E10 (las clases de la ABGE 109 sugeridas), E11 (discontinuidades), E13 (sondeos
inclinados), E14 (fotografías de las cajas), E15 (seguir en roca después del impenetrable), E19 (el perfil SR y SM en
PDF y DXF), EF4 (RQD, IQR y recuperación), EF16 (Lugeon) — RockFace Terra 1.7.0.
