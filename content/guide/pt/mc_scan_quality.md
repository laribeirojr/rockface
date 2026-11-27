# MC → Aquisição: médias não locais, artefatos de anel e qualidade da imagem

## Para que serve

Três ferramentas para um volume de microtomografia reconstruído: limpar o ruído com o **filtro de médias não locais**
preservando bordas e textura fina, retirar os **artefatos de anel** que um detector deixa em torno do centro de
rotação, e medir a **qualidade da imagem** — o ruído (SNR), quanto duas fases se distinguem (CNR), o endurecimento do
feixe (cupping) e a resolução espacial (MTF) —, para comparar aquisições feitas com ajustes diferentes.

## Antes de começar

Uma amostra com um volume de microtomografia (MC → Importar). Para a qualidade da imagem, uma segmentação do mesmo
tamanho com um segmento por material da aquisição (MC → Segmentação, ou pintada).

## Passo a passo

1. Abra o volume e vá a **MC → Aquisição**.
2. **Filtro de médias não locais**: escolha o **Modo** — *3D (volume inteiro)* ou *2D (fatia a fatia)* —, deixe
   **Estimar** marcado para que o σ do ruído seja medido no volume (ou desmarque e digite o σ), ajuste a
   **Intensidade** e clique em **Aplicar**. Um volume novo é criado; o σ usado aparece e fica no seu histórico.
3. **Artefatos de anel**: clique em **Centro do plugue** (ou digite um ou mais centros como `cy, cx; cy, cx`, em
   voxels), escolha a **Mediana ao longo do raio**, se preciso o **Raio mínimo** e o **Raio máximo** e o valor de
   **Fundo abaixo de**, e clique em **Pré-visualizar esta fatia** — a fatia antes e depois aparece lado a lado, com a
   maior correção. **Aplicar** corrige todas as fatias axiais num volume novo.
4. **Qualidade da imagem**: escolha a **Segmentação**; marque os segmentos cujo **SNR** quer; escolha as duas fases
   do **CNR**, a região do **Cupping** (*Todos os segmentos* para a amostra inteira, ou um segmento) e os dois lados
   de uma borda para a **MTF** (eles precisam se tocar, p. ex. a amostra e o ar em volta); **Medir**. Uma linha entra
   na tabela; o gráfico mostra a MTF (ou o perfil radial). **Exportar CSV** salva a tabela; **Limpar a tabela** a
   esvazia.

## Opções

| Campo | O que muda |
|---|---|
| Modo | 3D compara retalhos 3D no volume inteiro; 2D filtra cada fatia axial sozinha (mais rápido, suaviza menos entre fatias) |
| Intensidade (× σ do ruído) | O parâmetro h do filtro como múltiplo de σ: cerca de 0,45–0,6 em 3D e 0,6–0,8 em 2D; maior suaviza mais |
| σ do ruído / Estimar | σ do ruído, medido pelos detalhes de ondaleta mais finos de uma caixa central, ou digitado |
| Tamanho do retalho, Distância de busca | O tamanho dos retalhos comparados e até onde, em torno de um voxel, eles são procurados (5 e 6 voxels) |
| Modo rápido | O algoritmo rápido do filtro (mesmo resultado, a menos de uma pequena fração do ruído) |
| Centros (voxels) | Um ou mais centros de rotação; vazio ou "auto" = o centro do cilindro do plugue |
| Mediana ao longo do raio | A largura (voxels) em que a tendência radial lenta é preservada: maior retira anéis mais largos |
| Raio mínimo / máximo, Transição | Só os raios do intervalo são corrigidos, a correção entrando aos poucos ao longo da transição |
| Fundo abaixo de | Valores de cinza abaixo dele (o ar em volta de um plugue) ficam fora das medianas dos anéis |
| SNR de | Média / desvio-padrão dos valores de cinza de cada segmento marcado |
| CNR entre | \|média A − média B\| / √(σA² + σB²) |
| Cupping de | (média na borda − média no centro) / média na borda × 100, no perfil radial em torno do eixo da região; centro: até 20 % do raio; borda: 80–95 % |
| MTF através da borda | Lado A e lado B de uma borda que se tocam |
| Faixa da borda (voxels) | Meia largura da faixa em torno da borda usada para a MTF: pelo menos quatro vezes o borrão esperado |

## Como funciona

* **Médias não locais** (Buades, Coll & Morel 2005; modo rápido de Darbon et al. 2008): cada voxel passa a ser a
  média dos voxels cuja vizinhança se parece com a sua, ponderada pela semelhança. O σ do ruído é a mediana do valor
  absoluto dos coeficientes de detalhe diagonais de Haar mais finos / 0,6745 (Donoho & Johnstone 1994). O filtro é o
  do scikit-image, executado em blocos de fatias com a margem de que precisa, de modo que qualquer volume dá o mesmo
  resultado que uma única chamada sobre o arranjo inteiro.
* **Anéis** (Sijbers & Postnov 2004): em torno de um centro, a mediana da imagem polar ao longo do ângulo dá um valor
  por raio; sua tendência lenta (uma mediana ao longo do raio) é a amostra real, o resto é o viés do anel, subtraído
  de cada pixel no seu próprio raio — a imagem nunca é reamostrada, então a textura não é borrada.
* **Cupping** (Brooks & Di Chiro 1976): o valor de cinza médio em função da distância ao eixo da região (paralelo a
  z, pelo seu centroide).
* **MTF** (método da borda, ISO 12233; Cunningham & Fenster 1987): em fatias axiais igualmente espaçadas, a interface
  é o contorno subvoxel do lado A suavizado de um voxel; cada voxel da faixa dá sua distância com sinal ao contorno
  (negativa em A) e seu valor de cinza; a média por distância (classes de um décimo de voxel) é a função de
  espalhamento da borda; sua derivada, de área unitária, é a função de espalhamento da linha (sua FWHM); o módulo da
  sua transformada de Fourier é a MTF. O detalhe resolvível a 50 % e 10 % é 1/(2f) nas frequências em que a MTF cai a
  0,5 e 0,1. Testado em tubos borrados: f50 dentro de 4 % e a FWHM dentro de 8 % dos valores gaussianos exatos.

## Por script

```python
v = prj.volume("plug")
clean = v.nlm(mode="3d", strength=0.55)               # σ estimado; v.nlm(mode="2d", sigma=12.0)
p = v.rings_preview(120, centers=[(512, 498)])        # antes, depois, perfis
rings_off = v.remove_rings(centers=None, median_size=17, radius_range=(20, None))
row = v.quality("plug segmentation", snr=[1, 2], cnr=(1, 2), cupping="all", mtf=(1, 3))
row.resolvable_50_um, row.lsf_fwhm_um, row.cupping_pct, row.failed
v.quality_csv("quality.csv")
```

## Limites e problemas comuns

* As médias não locais de um volume grande em 3D demoram; experimente antes o modo 2D ou um recorte.
* Nem todo padrão radial é um anel: um leque de linhas finas saindo de um ponto (um "zinger" de um pixel defeituoso
  do detector) não é constante ao longo do raio e não pode ser retirado depois da reconstrução — precisa ser tratado
  nas projeções.
* A MTF funciona melhor com uma borda mais ou menos paralela a z (a parede de um tubo); uma interface horizontal é
  cortada obliquamente pelas fatias axiais e parece mais borrada do que é. Uma métrica que não pode ser calculada
  (dois segmentos que não se tocam) é informada sem impedir as demais.
* Use segmentos homogêneos, longe das interfaces, para o SNR; e a seção inteira da amostra para o cupping.

## Cobertura

GV29 (médias não locais), GV30 (artefatos de anel), GV31 (métricas de qualidade da imagem) — as funções do
GeoSlicer 2.10.0.
