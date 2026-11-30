# RockFace Terra: el SPT y el perfil del sondeo

## Para qué sirve

Cargar el **SPT** de un sondeo a percusión metro a metro, como lo anotó el sondista — los golpes de cada segmento de
15 cm, la penetración con el peso propio del martillo, la fracción de un segmento interrumpido —, obtener el
**N_SPT** y las dos curvas de resistencia, comparar el sondeo con el **criterio de parada**, revisarlo en la oficina
con la lista de **pendientes** e imprimir el **perfil del sondeo** en PDF o DXF con la identidad de su empresa.

## Antes de empezar

Una obra con un sondeo a percusión (SP) o mixto (SM), sus capas y sus niveles de agua (vea *RockFace Terra: obras,
sondeos, capas y niveles de agua*). Para el perfil, indique la empresa una vez: **SPT y perfil → Empresa…** (nombre,
dirección, teléfono, correo, el responsable técnico con el registro profesional y una imagen del logotipo).

## Paso a paso

1. Elija el sondeo en la lista o en el mapa y abra la pestaña **SPT y perfil**.
2. Complete el encabezado del sondeo: **Método**, **Diámetro (mm)**, **Revestimiento final (m)** y, si el sondeo no
   terminó por el criterio de la norma, el **Motivo del fin**.
3. Haga clic en **Agregar los metros**: una fila por metro de 1 m hasta la profundidad final. En cada fila escriba
   los golpes del 1º, 2º y 3º segmentos; los centímetros quedan en 15, salvo que el segmento haya sido menor. Las
   columnas *Como se escribe* y *N_SPT* siguen lo que escribe: "9" para 2 + 4 + 5 golpes, "30/8" cuando 30 golpes
   hincaron solo 8 cm, "P/45" para 45 cm con el peso del martillo. Un signo de interrogación indica una entrada fuera
   de las reglas; su ayuda dice cuál.
4. **Guardar los SPT**. Cada profundidad recibe su muestra, "Am 01 (1,00–1,45)".
5. **Revisar**: el cuadro *Pendientes* dice si se alcanzó el criterio de parada y lista lo que falta — un metro sin
   SPT, un SPT sin capa o sin muestra, una capa sin material o sin estado, un estado que el N contradice, ningún nivel
   de agua ni "sondeo seco", ningún motivo para un fin anticipado.
6. **Completar los estados**: la compacidad o consistencia de cada capa a partir de su N, donde no haya. Corrija lo
   necesario en la pestaña **Sondeo** y luego **Marcar como revisado**.
7. Elija la diagramación del perfil — **20 m por hoja A4** o **1:100** —, las **Curvas del SPT** y el **Idioma del
   perfil**, mire la vista previa y haga clic en **Perfil en PDF…** o **Perfil en DXF…**; **Perfiles de todos los
   sondeos…** escribe un archivo por SP y SM de la obra.

## Opciones

| Campo | Qué cambia |
|---|---|
| Criterio de parada | NBR 6484:2020 (5.2.4.2) por defecto; tres opciones de contratos: 5 m con N > 40 o más de 10 m con N > 30; 3 m con N > 15; 15 m y luego 5 m con N > 15 |
| Metros por hoja | 20 m por hoja A4, con hojas agregadas cuando hace falta; o 1:100 (18 m por hoja A4) |
| Curvas del SPT | Los 30 cm iniciales a trazos y los 30 cm finales (N_SPT) continuos (ABGE 109), o solo el N_SPT |
| Idioma del perfil | Inglés, español o portugués, cualquiera que sea el idioma del programa |

## Cómo funciona

* El **N_SPT** es la suma de los golpes del 2º y 3º segmentos (NBR 6484:2020). La hinca se interrumpe con más de 30
  golpes en un segmento o con 5 golpes sin avance; el perfil escribe la fracción de ese segmento y el punto de la
  curva va al borde derecho. La penetración con el peso del martillo cuenta como segmentos sin golpes.
* **Criterio de parada** (NBR 6484:2020, 5.2.4.2, cuando el contratante no dio otro): 10 m seguidos con N ≥ 25, 8 m
  con N ≥ 30 o 6 m con N ≥ 35. Una interrupción cuenta como por encima de todos los límites.
* **Estados** (NBR 6484:2020, anexo A): arenas y limos arenosos por la compacidad, arcillas y limos arcillosos por la
  consistencia, a partir de la mediana de los N de los SPT dentro de la capa.
* **El perfil** lleva lo que la ABGE 103 pide del perfil individual: empresa, cliente, obra, sondeo, ubicación, método
  y diámetro, cota de la boca, SIRGAS 2000 / UTM y latitud–longitud, fechas, la tabla del nivel de agua con el
  revestimiento, los golpes por segmento, el N_SPT, las muestras, el perfil con sus tramas, la descripción con origen,
  color y estado, el motivo del fin y el responsable con su registro. Las tramas son del propio RockFace.
* **DXF**: AutoCAD R12, en milímetros, cada elemento en su capa (FRAME, TEXT, GRID, HATCH, PROFILE, CONTACT, SAMPLES,
  BLOWS, CURVE_N, CURVE_N0, WATER); las hojas una al lado de la otra.

## Desde un script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.set_spt("SP-01", 1.0, text="2/15 4/15 5/15")     # o blows=[2, 4, 5]
s.set_spt("SP-01", 11.0, text="12/15 30/8")        # interrumpido
s.spt("SP-01")[0]["n"]                             # 9
s.stopping("SP-01")                                # {"reached": …, "depth_m": …, "rule": …}
s.pending("SP-01"); s.fill_states("SP-01")
prj.set_terra_company(name="ILLUSTRATIVE Ltda.", responsible="Ing. ILLUSTRATIVE", registry="Reg. 000000")
s.write_log("SP-01", "SP-01.pdf", lang="es")       # o .dxf; metres_per_sheet=18, curves="nspt"
s.write_logs("perfiles", fmt="pdf")
```

## Límites y problemas comunes

* La parte en roca de un sondeo mixto o rotativo (maniobras, recuperación, RQD, clases de la ABGE 109) se registra en
  la pestaña **Roca** (*RockFace Terra: sondeos rotativos y mixtos*); el boletín SM o SR la muestra al lado del SPT.
* Las tramas siguen las convenciones usuales del dibujo geológico; la NBR 13441 no es pública y no se reproduce.
* El logotipo se dibuja solo en el PDF; el DXF deja el espacio.

## Cobertura

COVERAGE E3 (carga de campo metro a metro), E4 (revisión en la oficina y pendientes), E5 (N_SPT y las dos curvas), E6
(el perfil SPT, 20 m por hoja), E7 (los perfiles en DXF), E29 (la identidad de la empresa), G20 (informes con su
encabezado y en tres idiomas) — RockFace Terra 1.6.0.
