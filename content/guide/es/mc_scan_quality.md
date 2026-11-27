# MC → Escaneo: medias no locales, artefactos de anillo y calidad de la imagen

## Para qué sirve

Tres herramientas para un volumen de microtomografía reconstruido: limpiar el ruido con el **filtro de medias no
locales** conservando bordes y textura fina, quitar los **artefactos de anillo** que un detector deja alrededor del
centro de rotación, y medir la **calidad de la imagen** — su ruido (SNR), cuánto se distinguen dos fases (CNR), el
endurecimiento del haz (cupping) y la resolución espacial (MTF) —, para comparar escaneos hechos con ajustes
distintos.

## Antes de empezar

Una muestra con un volumen de microtomografía (MC → Importar). Para la calidad de la imagen, una segmentación del
mismo tamaño con un segmento por material del escaneo (MC → Segmentación, o pintada).

## Paso a paso

1. Abra el volumen y vaya a **MC → Escaneo**.
2. **Filtro de medias no locales**: elija el **Modo** — *3D (volumen entero)* o *2D (corte a corte)* —, deje
   **Estimar** marcado para que el σ del ruido se mida en el volumen (o desmárquelo y escriba σ), ajuste la
   **Intensidad** y pulse **Aplicar**. Se crea un volumen nuevo; el σ usado se muestra y queda en su historial.
3. **Artefactos de anillo**: pulse **Centro del plug** (o escriba uno o más centros como `cy, cx; cy, cx`, en
   vóxeles), elija la **Mediana a lo largo del radio**, si hace falta el **Radio mínimo** y el **Radio máximo** y el
   valor de **Fondo por debajo de**, y pulse **Vista previa de este corte** — el corte antes y después aparece lado a
   lado, con la mayor corrección. **Aplicar** corrige todos los cortes axiales en un volumen nuevo.
4. **Calidad de la imagen**: elija la **Segmentación**; marque los segmentos cuyo **SNR** quiere; elija las dos fases
   del **CNR**, la región del **Cupping** (*Todos los segmentos* para la muestra entera, o un segmento) y los dos
   lados de un borde para la **MTF** (deben tocarse, p. ej. la muestra y el aire alrededor); **Medir**. Una fila se
   añade a la tabla; el gráfico muestra la MTF (o el perfil radial). **Exportar CSV** guarda la tabla; **Vaciar la
   tabla** la vacía.

## Opciones

| Campo | Qué cambia |
|---|---|
| Modo | 3D compara parches 3D en todo el volumen; 2D filtra cada corte axial por separado (más rápido, suaviza menos entre cortes) |
| Intensidad (× σ del ruido) | El parámetro h del filtro como múltiplo de σ: cerca de 0,45–0,6 en 3D y 0,6–0,8 en 2D; mayor suaviza más |
| σ del ruido / Estimar | σ del ruido, medido con los detalles de ondícula más finos de una caja central, o escrito |
| Tamaño del parche, Distancia de búsqueda | El tamaño de los parches comparados y hasta dónde, alrededor de un vóxel, se buscan (5 y 6 vóxeles) |
| Modo rápido | El algoritmo rápido del filtro (mismo resultado salvo una pequeña fracción del ruido) |
| Centros (vóxeles) | Uno o más centros de rotación; vacío o "auto" = el centro del cilindro del plug |
| Mediana a lo largo del radio | El ancho (vóxeles) en que se conserva la tendencia radial lenta: mayor quita anillos más anchos |
| Radio mínimo / máximo, Transición | Solo se corrigen los radios del intervalo, con la corrección entrando poco a poco a lo largo de la transición |
| Fondo por debajo de | Los valores de gris por debajo (el aire alrededor de un plug) quedan fuera de las medianas de los anillos |
| SNR de | Media / desviación estándar de los valores de gris de cada segmento marcado |
| CNR entre | \|media A − media B\| / √(σA² + σB²) |
| Cupping de | (media en el borde − media en el centro) / media en el borde × 100, en el perfil radial alrededor del eje de la región; centro: hasta el 20 % del radio; borde: 80–95 % |
| MTF a través del borde | Lado A y lado B de un borde que se tocan |
| Banda del borde (vóxeles) | Semiancho de la banda alrededor del borde usada para la MTF: al menos cuatro veces el desenfoque esperado |

## Cómo funciona

* **Medias no locales** (Buades, Coll & Morel 2005; modo rápido de Darbon et al. 2008): cada vóxel pasa a ser la
  media de los vóxeles cuyo vecindario se parece al suyo, ponderada por la semejanza. El σ del ruido es la mediana del
  valor absoluto de los coeficientes de detalle diagonales de Haar más finos / 0,6745 (Donoho & Johnstone 1994). El
  filtro es el de scikit-image, ejecutado en bloques de cortes con el margen que necesita, de modo que cualquier
  volumen da el mismo resultado que una sola llamada sobre el arreglo entero.
* **Anillos** (Sijbers & Postnov 2004): alrededor de un centro, la mediana de la imagen polar a lo largo del ángulo da
  un valor por radio; su tendencia lenta (una mediana a lo largo del radio) es la muestra real, el resto es el sesgo
  del anillo, restado de cada píxel en su propio radio — la imagen nunca se remuestrea, así que la textura no se
  desenfoca.
* **Cupping** (Brooks & Di Chiro 1976): el valor de gris medio en función de la distancia al eje de la región
  (paralelo a z, por su centroide).
* **MTF** (método del borde, ISO 12233; Cunningham & Fenster 1987): en cortes axiales igualmente espaciados, la
  interfaz es el contorno subvóxel del lado A suavizado un vóxel; cada vóxel de la banda da su distancia con signo al
  contorno (negativa en A) y su valor de gris; su media por distancia (clases de una décima de vóxel) es la función de
  dispersión del borde; su derivada, de área unitaria, es la función de dispersión de línea (su FWHM); el módulo de su
  transformada de Fourier es la MTF. El detalle resoluble al 50 % y al 10 % es 1/(2f) en las frecuencias en que la MTF
  cae a 0,5 y 0,1. Probado en tubos desenfocados: f50 dentro del 4 % y la FWHM dentro del 8 % de los valores
  gaussianos exactos.

## Desde un script

```python
v = prj.volume("plug")
clean = v.nlm(mode="3d", strength=0.55)               # σ estimado; v.nlm(mode="2d", sigma=12.0)
p = v.rings_preview(120, centers=[(512, 498)])        # antes, después, perfiles
rings_off = v.remove_rings(centers=None, median_size=17, radius_range=(20, None))
row = v.quality("plug segmentation", snr=[1, 2], cnr=(1, 2), cupping="all", mtf=(1, 3))
row.resolvable_50_um, row.lsf_fwhm_um, row.cupping_pct, row.failed
v.quality_csv("quality.csv")
```

## Límites y problemas comunes

* Las medias no locales de un volumen grande en 3D tardan; pruebe antes el modo 2D o un recorte.
* No todo patrón radial es un anillo: un abanico de líneas finas que salen de un punto (un "zinger" de un píxel
  defectuoso del detector) no es constante a lo largo del radio y no se puede quitar después de la reconstrucción —
  hay que tratarlo en las proyecciones.
* La MTF funciona mejor con un borde más o menos paralelo a z (la pared de un tubo); una interfaz horizontal queda
  cortada en oblicuo por los cortes axiales y parece más desenfocada de lo que es. Una métrica que no se puede
  calcular (dos segmentos que no se tocan) se informa sin detener las demás.
* Use segmentos homogéneos, lejos de las interfaces, para el SNR; y la sección entera de la muestra para el cupping.

## Cobertura

GV29 (medias no locales), GV30 (artefactos de anillo), GV31 (métricas de calidad de la imagen) — las funciones de
GeoSlicer 2.10.0.
