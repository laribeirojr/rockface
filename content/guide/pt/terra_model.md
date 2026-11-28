# RockFace Terra: o terreno e o modelo geológico 3D

## Para que serve

Construir o subsolo de um local em três dimensões:

* o **terreno**, a partir de pontos de levantamento, linhas de quebra e nuvens de pontos, sob os mapas e ortofotos do
  próprio local;
* o **modelo geológico**, uma pilha de superfícies feita a partir das sondagens: o topo de cada unidade até o fundo do
  modelo;
* as **saídas**: um furo virtual em qualquer ponto, seções cortadas do modelo, os sólidos de cada unidade com os
  volumes, e o modelo em DXF, IFC, LandXML e OBJ.

O modelo é feito a partir dos furos a cada vez. Mudar uma camada ou o terreno o muda.

## Antes de começar

Um local com furos que tenham coordenadas, cota do terreno e camadas com uma **unidade** (AT, AL, SR…). Os pontos de
terreno são opcionais: sem eles, o terreno é feito com as bocas dos furos.

O local de exemplo tem um levantamento topográfico, uma falha no modelo e duas etapas de terraplenagem.

## Passo a passo — Terreno e mapas

1. Abra a aba **Modelo 3D** e depois **Terreno e mapas**.
2. Clique em **Importar pontos…** e escolha um ou mais arquivos:
   * texto (CSV, TXT, XYZ, PTS), com ou sem títulos, qualquer separador, vírgula decimal;
   * planilhas (XLSX, ODS);
   * DXF (pontos, faces 3D, polilinhas 3D e polilinhas numa cota — as polilinhas viram linhas de quebra);
   * LandXML (os pontos de uma superfície, CgPoints e linhas de quebra);
   * nuvens de pontos: PLY ASCII e LAS. Uma nuvem grande é rarefeita na malha de **Rarefazer numa malha de**.
3. Marque ou desmarque **As bocas dos furos são pontos do terreno**.
4. Em **Mapas e ortofotos**, **Adicionar um mapa…** posiciona uma imagem pelo arquivo de georreferência ao lado
   (.pgw, .jgw, .tfw, .wld) ou pelos limites `[x0, y0, x1, y1]`. Ajuste a opacidade (0–1); os mapas são desenhados na
   ordem da tabela.
5. Acrescente **pontos de interesse**: nome, x, y, tipo (landmark, access, utility, building, water, benchmark, other)
   e notas.
6. Clique em **Salvar**. Os mapas e os pontos de interesse aparecem também no **Mapa dos pontos**. **Folha do
   terreno…** grava as curvas de nível com os furos e os pontos de interesse (PDF, DXF, Word).

## Passo a passo — O modelo geológico

1. Abra **Modelo geológico**.
2. Escolha as configurações (veja *Opções*): a célula da malha, como as camadas acompanham o terreno, a interpolação,
   um furo mestre, as bordas, o fundo, a ordem das unidades e os furos a excluir.
3. Acrescente **falhas** (uma linha em planta, o lado abatido, o rejeito — um valor, ou `SAP 1; RO 2` por unidade — e
   a unidade a partir da qual vale), **superfícies de erosão** (pontos e a unidade que preenche o espaço erodido) e
   **escorregamentos** (um contorno, uma superfície de ruptura e um deslocamento).
4. Clique em **Construir o modelo**. A tabela mostra a situação de cada furo — mestre, compatível, incompatível,
   excluído, sem camadas, fora das bordas — e a maior diferença. Os alertas são a conferência do modelo final.
5. O bloco-diagrama mostra o modelo visto da direção escolhida em **Visto de**, **Altura** e **Exagero**.

## Passo a passo — Saídas

1. Digite um ponto (x, y) e clique em **Furo virtual**: as camadas do modelo ali. **Perfis nos furos (CSV)…** grava
   as camadas do modelo em cada furo.
2. **Sólidos e volumes**: o volume de cada unidade. Limite-os com:
   * **Limite do volume**: `x0 y0 x1 y1 zmín zmáx`;
   * **Deslocamento vertical**;
   * **Interfaces cortadas pelo limite** (desmarque para mantê-las inteiras acima e abaixo);
   * **Unidades visíveis**.
3. Exporte com **DXF…**, **IFC…**, **LandXML…** ou **OBJ…**.
4. **Planta…** grava a espessura ou o topo de uma unidade, ou o terreno, em curvas. **Bloco-diagrama…** grava a figura
   do modelo.
5. Uma seção pode ser **cortada do modelo**: nas configurações da seção, escolha o modelo como fonte
   (`source="model"` num script).

## Opções

| Campo | O que muda |
|---|---|
| Célula da malha | O tamanho das células do modelo (0 = cerca de 40 000 células nas bordas) |
| Camadas | Acompanhando o terreno: as espessuras são interpoladas e empilhadas sob o terreno. Horizontais: as cotas dos contatos são interpoladas |
| Interpolação | Linear nos triângulos dos furos, com o furo mais próximo fora deles; ou inverso da distância |
| Furo mestre | A sequência de unidades dele vence onde os furos discordam |
| Bordas do modelo | O limite do local, ou a envoltória dos furos; com uma margem |
| Fundo do modelo | A cota do fundo; vazio = 2 m abaixo do fim mais profundo dos furos |
| Ordem das unidades | Unidades que vêm primeiro, nessa ordem |
| Furos excluídos | Furos deixados fora do modelo |

## Como funciona

* **O modelo do terreno** é uma triangulação dos pontos (Delaunay). As linhas de quebra são seguidas: os vértices e
  pontos ao longo delas entram na triangulação.
* **A ordem das unidades** vem dos furos: uma unidade acima de outra num furo vem primeiro. Quando os furos discordam,
  vence o furo mestre; senão, a unidade de menor profundidade média.
* **Cada furo** vira uma coluna de cotas de contato. Uma unidade que falta num furo não tem espessura ali. Uma unidade
  abaixo do fim de um furo recebe a espessura do furo mais próximo que a atravessou.
* **As superfícies** são interpoladas na malha e mantidas em ordem em toda parte. A unidade da base vai até o fundo do
  modelo.
* **Falhas**: os furos do lado abatido são devolvidos pelo rejeito, as superfícies são interpoladas e o lado abatido
  é rebaixado de novo. O degrau fica na falha.
* **A erosão** corta todo contato acima da sua superfície; o espaço erodido é preenchido pela sua unidade. Um
  **escorregamento** desloca o material acima da superfície de ruptura, dentro do contorno.
* **A conferência do modelo final**: os contatos descritos em cada furo contra o modelo no furo, a ordem das
  superfícies, furos incompatíveis e excluídos, furos fora das bordas.
* **Sólidos**: as células de uma unidade viram um sólido triangulado fechado (topo, base e paredes). O volume é
  calculado a partir do sólido; a tabela de volumes soma a espessura de cada célula.
* **IFC**: IFC4, um elemento geográfico por unidade com um conjunto de faces trianguladas em metros e a cor da
  unidade. **LandXML**: o terreno e o topo de cada unidade como superfícies TIN. **DXF**: faces 3D numa camada por
  unidade.

## Por script

```python
s = prj.terra_example()
s.import_terrain("levantamento.csv", replace=True)    # ou .xlsx, .ods, .dxf, .xml, .ply, .las
s.set_maps([{"path": "orto.png", "opacity": 0.6}])    # posicionada por orto.pgw
s.set_geomodel(mode="terrain", faults=[{"line": [[x0, y0], [x0, y1]], "side": "right", "throws": {"RO": 2.0}}])
m = s.geomodel()                                      # ordem, unidades, volumes, furos, alertas
s.virtual_borehole(x, y)                              # as camadas num ponto
s.export_geomodel("modelo.ifc")                       # .dxf, .ifc, .xml (LandXML), .obj
s.geomodel_sheet("bloco.pdf", kind="block", azimuth=225, exaggeration=5)
mm = rf.geomodel.compute(prj.raw, s.id)               # o modelo em si: contacts_at, solids, along
```

## Limites e problemas comuns

* O modelo é tão bom quanto os furos: entre furos distantes, é uma interpolação. Leia os alertas e as diferenças dos
  furos.
* Nuvens LAZ não são lidas: descomprima para LAS antes. Arquivos de georreferência com rotação não são suportados.
* Mapas online não são usados: o RockFace funciona sem rede.
* Modelos grandes: a célula é aumentada quando o modelo teria células demais, e um alerta avisa.

## Cobertura

COVERAGE G3, G4, G15, G16, G17, G18, G19 — RockFace Terra 1.11.0.
