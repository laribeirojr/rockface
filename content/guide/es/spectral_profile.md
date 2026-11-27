# MC → Escaneo: el perfil espectral (segmentación multienergía y de doble energía)

## Para qué sirve

Distinguir minerales por **cómo cambia su atenuación de rayos X con la energía**. Dos minerales pueden verse iguales a
una tensión del tubo, pero la parte fotoeléctrica de la atenuación, que crece rápido con el número atómico, cae
deprisa cuando la energía sube, mientras que la dispersión Compton, que sigue la densidad electrónica, casi no
cambia. Un **escaneo multienergía** de una sección (un corte por tensión) encuentra qué clases tiene la muestra; dos
**volúmenes de doble energía** de la muestra entera dan la segmentación 3D. Cada clase recibe su densidad
electrónica, número atómico efectivo (Zeff), densidad y un mineral sugerido.

## Antes de empezar

* **Parte 1:** el escaneo multienergía importado como un volumen cuyos cortes son las tensiones (MC → Importar) y, si
  la tiene, una segmentación de la región de la muestra (SOI) en ese corte. Patrones de fórmula y densidad conocidas,
  escaneados junto a la muestra (por defecto teflón, cuarzo y aluminio, las copas de referencia de MC → Más),
  calibran las propiedades.
* **Parte 2:** dos volúmenes del mismo tamaño, uno por tensión (preferiblemente alineados), una segmentación de la
  región de interés y una segmentación de las referencias (un segmento llamado *Air* y uno por patrón, con el nombre
  de la tabla) o nada — se pueden encontrar fuera de la región.

## Paso a paso

**Parte 1 — escaneo multienergía**

1. Abra el volumen multienergía; **MC → Escaneo → Perfil espectral — escaneo multienergía**.
2. Escriba la **Energía del primer y último corte (kV)**; los cortes intermedios están igualmente espaciados.
   **Cortes usados** deja fuera extremos ruidosos o saturados (tres como mínimo).
3. Elija el **Exponente b** (−3,5 por defecto; −3 a −3,5 es lo usual) o marque **Estimar con los patrones**.
4. Elija la **Región de interés** y deje **Calibrar con los patrones** marcado; edite la tabla de patrones (nombre,
   fórmula, densidad). Los patrones se **buscan fuera de la región**, o se toman de los segmentos de la **Segmentación
   de los patrones** que lleven sus nombres.
5. Elija el **Método**, el número de **Grupos** y la **Confianza mínima**; **Agrupar y segmentar**. Se crea una
   segmentación del corte; se listan las clases, su proporción, densidad y Zeff y el mineral sugerido; el gráfico
   muestra el plano (c, a) con una elipse de 2σ por clase.
6. **Nombrar los segmentos por los minerales** renombra los segmentos (los nombres repetidos se numeran). **Verificar
   estabilidad** repite el agrupamiento con pequeños cambios y crea un mapa de la concordancia.

**Parte 2 — doble energía 3D**

1. En **Perfil espectral — doble energía 3D** elija el **Volumen de la primera** y **de la segunda energía**, la
   **Región de interés** y las **Referencias** (una segmentación, o *Buscarlas fuera de la región*).
2. Elija el **Método**: *Agrupar los volúmenes 3D* (indique el número de **Grupos**; cuente también los poros), o
   *Clases del escaneo multienergía* (elija las **Clases de la segmentación** hecha en la Parte 1 y el **Escaneo
   multienergía**).
3. **Segmentar los volúmenes 3D**. El informe dice dónde se encontró el corte del escaneo y su correlación, qué tan
   bien se ajustan las referencias, y las propiedades de cada clase; **Exportar las propiedades (CSV)** guarda la
   tabla.

## Opciones

| Campo | Qué cambia |
|---|---|
| Energía del primer y último corte | La tensión de cada corte del volumen multienergía |
| Cortes usados | Las energías usadas en el ajuste |
| Exponente b | El exponente de energía de la parte fotoeléctrica; cambiarlo redibuja el plano (c, a) |
| Región de interés | Solo se agrupan sus píxeles; los patrones se buscan fuera de ella |
| Patrones | Nombre, fórmula (p. ej. `CaMg(CO3)2`, `CaSO4·2H2O`) y densidad (g/cm³) |
| Método | Mezcla de gaussianas, k-medias o jerárquico (Ward, promedio, completo — sobre una muestra de 4000 píxeles); todo método termina como una gaussiana por grupo |
| Grupos | 2–16 (Parte 1), 2–12 (Parte 2) |
| Confianza mínima | Los píxeles cuya clase más probable queda por debajo se quedan sin clase (90 % por defecto en la Parte 1, 0 % en la Parte 2) |
| Referencias | Aire y patrones en los volúmenes de doble energía |

## Cómo funciona

* **El ajuste** (Alvarez & Macovski 1976): en cada píxel la atenuación por encima del aire se ajusta con
  `a·(E/E₀)^b + c`, E₀ la menor energía usada. `c` sigue la densidad electrónica ρe; `a` crece con ρe y rápido con
  Zeff. El aire es la décima parte más oscura de los píxeles fuera de la región.
* **La calibración** (Rutherford, Pullan & Isherwood 1976): con los patrones, `c = β·ρe` y `a/c = K·Zeff^n`. El ρe de
  una fórmula es densidad × Σ nZ / Σ nA (mol e⁻/cm³); Zeff es (Σ fᵢ Zᵢ^2,94)^(1/2,94), fᵢ la fracción de electrones
  de cada elemento (Spiers 1946); la densidad es ρe / 0,4995. Un patrón a más del 8 % de la calibración se señala.
  Cuando los patrones se buscan fuera de la región, los grupos de los espectros de fuera se asignan a los patrones en
  el orden que mejor calibra.
* **Los minerales**: el mineral de referencia más cercano en Zeff y densidad (cuarzo, calcita, aragonito, dolomita,
  anquerita, siderita, anhidrita, yeso, pirita, barita; Deer, Howie & Zussman 2013), o *Poros* por debajo de
  0,8 g/cm³.
* **Doble energía**: el valor de gris a la tensión k es `aire_k + S_k·ρe + T_k·ρe·Zeff^n`, lineal en S_k y T_k, así
  que el aire y los patrones lo ajustan sin las energías (n se busca con tres patrones o más); el ρe y el Zeff de cada
  vóxel salen del sistema 2×2. Encontradas automáticamente, el aire es la mitad más oscura de los vóxeles de fuera y
  los patrones son sus regiones conexas (erosionadas un vóxel), asignadas en el orden que mejor ajusta.
* **Clases del escaneo en 3D**: la media de las energías más altas del escaneo, a la escala de la razón entre los
  tamaños de píxel, se localiza en el primer volumen por correlación cruzada normalizada (Lewis 1995), cada 0,4 mm y
  luego corte a corte; cada clase, erosionada tres píxeles, da una gaussiana de los dos valores de gris (valores más
  allá de 3,5σ fuera), y cada vóxel va a su gaussiana más probable.
* **Estabilidad**: otro inicio aleatorio, b ± 0,2 y una décima parte de las energías fuera; las clases emparejadas con
  la primera ejecución por la mejor asignación.
* Verificado en un plug ILUSTRATIVO hecho con este modelo: las cinco clases (poros, cuarzo, calcita, dolomita, pirita)
  encontradas con todos los métodos, más del 99 % de los píxeles correctos, Zeff y densidad de la calcita dentro del
  3 %.

## Desde un script

```python
scan = prj.volume("multi-energy")
lab, res = scan.spectral_scan((40, 160), n=5, soi="scan region", standards=rf.spectral.STANDARDS)
[(c.name, c.mineral, c.density, c.zeff) for c in res.classes]
lab.name_after_minerals()
st = rf.spectral.stability(scan.array(), np.linspace(40, 160, scan.shape[0]), 5)
seg, report = prj.volume("80 kV").dual_energy("140 kV", roi="region", references="auto", method="cluster", n=5)
seg.spectral_properties("properties.csv")
```

## Límites y problemas comunes

* **Zeff y densidad son estimaciones**: la energía efectiva de un haz real depende del material (endurecimiento del
  haz), así que la densidad puede desviarse unos pocos por ciento y el Zeff de una clase con gran dispersión es
  ruidoso (vea su dispersión en la tabla).
* Los poros reciben densidad pero no Zeff: su parte fotoeléctrica es demasiado pequeña para medirla.
* Los granos de pocos vóxeles (puntos de pirita) no reciben clase propia en la segmentación 3D por las clases del
  escaneo.
* Una correlación por debajo de cerca de 0,4 indica que el corte del escaneo probablemente no está en los volúmenes:
  use *Agrupar los volúmenes 3D*.
* Las referencias encontradas automáticamente son una conjetura: revise el informe y los segmentos en la imagen.

## Cobertura

GV32 (perfil espectral) — la función de GeoSlicer 2.10.0.
