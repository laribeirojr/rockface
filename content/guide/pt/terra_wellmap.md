# RockFace Terra: mapa de furos e SIG

## Para que serve

Os furos de uma obra costumam ser mostrados em planta: onde está cada boca de furo, para onde vai um furo
desviado e o que há em volta — estradas, lotes, córregos, um levantamento antigo. O **mapa de furos** desenha os
furos em planta sobre os mapas de base, no sistema de coordenadas da obra, e grava o mapa e os furos nos formatos
que os programas de SIG e de CAD leem: as locações dos furos em shapefile, MapInfo e KML, o mapa em PDF
georreferenciado ou em imagem com seu arquivo de georreferência, e as curvas de um furo em arquivo LAS.

## Antes de começar

* Os furos precisam das coordenadas (leste e norte), dos furos ou de uma tabela de bocas de furo (veja *Tabelas de
  dados*). Os furos desviados precisam dos seus levantamentos de desvio.
* Abra o mapa em **Tabelas → Mapa de furos…**.
* Os sistemas de coordenadas precisam do pacote `pyproj`, que vem com o extra `formats` (`pip install
  "rockface[formats]"`).

## Passo a passo

1. **Sistema de coordenadas…** (no alto). O sistema da obra é SIRGAS 2000 / UTM por padrão, pelo código EPSG da
   obra. Digite um código EPSG ou parte de um nome, como `31983` ou `UTM zone 23S`, e escolha na lista. Um texto
   WKT ou PROJ também é aceito.
2. Aba **Mapa**:
   * a página, seu tamanho e orientação, as margens e o título (`{site}` coloca o nome da obra);
   * os **limites**: pelos furos, com uma margem em porcentagem, ou digitados (X e Y mínimos e máximos);
   * **trajetórias desviadas**: a trajetória de cada furo em planta, pelo levantamento de desvio, terminando num
     pequeno círculo no fundo do furo; sem elas, só as bocas;
   * o **símbolo**, seu tamanho e cor; ou um **esquema** (veja *Compositor de perfis*) e o valor que ele lê, como o
     tipo do furo ou uma coluna de uma tabela de bocas, para dar a cada furo seu símbolo, cor e tamanho;
   * dois **rótulos** ao lado de cada boca: o ID do furo, a cota, a profundidade final, o tipo ou qualquer coluna de
     uma tabela de bocas;
   * a **grade** com suas coordenadas, a **seta norte** e a **barra de escala**;
   * os **mapas de base** e os **mapas e ortofotos** mostrados ou ocultos.
3. Aba **Furos mostrados**: desmarque um furo para ocultá-lo no mapa.
4. Aba **Mapas de base**:
   * **Adicionar um arquivo vetorial…**: shapefiles (`.shp` com seus `.dbf` e `.prj`), DXF, KML e KMZ, GPX, MapInfo
     MIF/MID e E00 sem compressão. Pontos, linhas e polígonos são lidos com seus atributos.
   * O sistema do próprio arquivo (seu `.prj`, ou longitude e latitude em WGS 84 para KML, GPX e MIF) é usado para
     reprojetá-lo no sistema da obra. Um arquivo sem sistema é tomado como da obra quando fica perto dos furos;
     caso contrário, o RockFace pergunta em que sistema ele está.
   * Cada camada tem a cor e a espessura da linha, o preenchimento dos polígonos, um rótulo dos pontos tirado de um
     dos seus atributos, e é mostrada ou oculta pela sua marca.
   * **Adicionar uma página de PDF…**: uma página com georreferência (um PDF geoespacial) é recortada na área do
     mapa e adicionada aos mapas e ortofotos da obra, no lugar certo; uma página comum é posicionada pelas
     coordenadas dos seus cantos, que você digita. Imagens com arquivo de georreferência são adicionadas
     em **Mapas e ortofotos** (veja *O terreno e o modelo geológico 3D*).
5. **Exportar**:
   * **PDF**: vetorial e georreferenciado (um PDF geoespacial que os programas de SIG posicionam no mapa); **PDF
     (imagem)**: a página como imagem, também georreferenciada;
   * **DXF**, **DWG**, **SVG**, **EPS**, **EMF**: a folha como desenho;
   * **PNG**, **JPEG**, **TIFF**, **BMP**, **GIF**: só a área do mapa, na resolução escolhida, com seu arquivo de
     georreferência (`.pgw`, `.jgw`, `.tfw`…) e seu `.prj`, para que um programa de SIG a posicione;
   * **SHP**: as bocas com seus atributos e as trajetórias num segundo arquivo (`_paths.shp`), no sistema da obra;
     **MIF**, **KML**, **KMZ**: o mesmo em WGS 84.
6. Um mapa também pode ir para um perfil: no *Compositor de perfis*, a aba **Desenho**, **Acrescentar → Mapa de
   furos** desenha o mapa numa caixa do cabeçalho ou do rodapé, com o furo do perfil destacado em vermelho.
7. **Tabelas → Exportar → Furo como LAS 2.0…** grava as colunas numéricas de um furo numa tabela de profundidade
   como arquivo LAS, para programas de análise de perfis.
8. **Escolher furos** e depois clique nos furos de uma seção em ordem no mapa (outro clique tira um); **Fazer uma
   seção de perfis…** os abre em *Seções de perfis, 3D e arquivos de projeto*.

## Como funciona

* O mapa tem a mesma escala nos dois eixos. A barra de escala e a razão 1:N são as da página impressa.
* A trajetória em planta é o afastamento horizontal do furo pelo levantamento de desvio (curvatura mínima por
  padrão): um furo de 60 m inclinado 30° da vertical chega a 30 m da boca.
* A reprojeção vai do sistema do arquivo ao da obra com o PROJ. Uma **grade de mudança de datum** (um arquivo
  NTv2 `.gsb`) pode ser dada num script para datums antigos; seus deslocamentos são aplicados a caminho do WGS 84.
* Um arquivo de georreferência guarda seis números: a largura do pixel, duas rotações (zero), a altura do pixel
  (negativa) e o centro do pixel do canto superior esquerdo.
* O PDF geoespacial guarda os cantos da área do mapa em latitude e longitude, com o sistema da obra, para que um
  programa de SIG posicione a página.

## Por script

```python
s = prj.terra_example()
print(s.crs())                                   # EPSG:31983
s.add_basemap("estradas.shp")                    # reprojetado pelo seu .prj
s.add_basemap("lotes.dxf", crs="EPSG:31983", fill="#e8efe0")
s.write_map("mapa.pdf", label2="elevation")      # PDF geoespacial
s.write_map("mapa.png", dpi=300)                 # com mapa.pgw e mapa.prj
s.write_holes("furos.shp")
s.write_las("Logs", "SP-01", "SP-01.las")
print(rf.transform_points([(-46.5, -23.5)], "EPSG:4326", s.crs()))
```

## Limites e problemas comuns

* Arquivos E00 comprimidos não são lidos: exporte a cobertura sem compressão.
* Textos, arcos, retângulos e elipses de MIF são ignorados; pontos, linhas, polilinhas e regiões são lidos.
* Um arquivo sem sistema longe dos furos só pode ser posicionado depois que você informar seu sistema.
* Um PDF geoespacial é posicionado pelos cantos da área do mapa; um mapa muito girado é posicionado pelo seu
  retângulo envolvente.
* Os mapas de base ficam guardados no projeto. Um shapefile grande aumenta o projeto.

## Cobertura

COVERAGE ST21, ST22, ST23, ST24 — RockFace Terra 1.19.0; ST25 — 1.20.0.
