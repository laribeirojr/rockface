# RockFace Tempo: migração, acumulações e as fases do petróleo

## Para que serve

Uma rocha geradora que expulsa óleo e gás é o começo de um sistema petrolífero, não o fim. Para onde foi o petróleo?
Quais estruturas encheram, quais derramaram, quais deixaram escapar para fora da área? Uma trapa tem óleo, gás ou óleo
com capa de gás, e o que sairia na superfície — um óleo de que densidade, quanto gás por metro cúbico? A aba
**Migração** responde a essas perguntas numa seção ou num modelo 3D, ao longo do tempo, ou num único mapa de
profundidade para uma avaliação rápida. Ela oferece:

* o **petróleo em componentes**: o óleo e o gás das cinéticas divididos do metano ao hexano e em grupos mais pesados,
  cada um com as suas constantes publicadas, e as suas frações pesadas caracterizadas por massa molar e densidade
  relativa;
* **cálculos de flash** com uma equação de estado: as fases (óleo, gás ou as duas) nas condições de cada trapa e na
  superfície, com a densidade API, a razão gás–óleo (RGO), a razão condensado–gás, as massas específicas, as
  viscosidades e os fatores volume de formação;
* a **envoltória de fases** de cada acumulação, com as condições da trapa sobre ela;
* a **probabilidade de uma trapa ter gás** e não óleo, dada a incerteza do gás da carga e da temperatura;
* **caminhos de fluxo e áreas de drenagem** no topo de um carreador, as **trapas** da sua estrutura, o **enchimento e
  derrame** delas (o gás fica, o óleo derrama) e as trapas que se juntam quando as duas estão cheias;
* **migração ao longo do tempo**: em cada passo a estrutura daquela idade e a carga expulsa desde o passo anterior; as
  acumulações levadas de um passo ao seguinte;
* **migração em um único mapa**: qualquer mapa de profundidade do projeto com uma carga, para avaliações rápidas;
* mapas das áreas de drenagem e das acumulações, as acumulações ao longo de uma seção e uma tabela das acumulações
  (CSV).

## Antes de começar

* Para um modelo: uma **seção** ou um **modelo 3D** (*RockFace Tempo: o modelo 2D numa seção*, *RockFace Tempo: o
  modelo 3D a partir de mapas*) cujos ajustes 1D tenham uma **rocha geradora** (*RockFace Tempo: geração e
  expulsão*), e um **carreador**: uma camada cujo topo o petróleo segue — por padrão a primeira camada com o papel de
  reservatório.
* Para um único mapa: um **mapa de profundidade** do topo do carreador (TVDSS, m) no projeto (*RockFace Tempo: o
  modelo da terra, os poços e a estratigrafia*). **Criar o mapa estrutural ILLUSTRATIVE** grava um mapa inventado com
  três domos.
* A **composição** do que as cinéticas geram. A divisão padrão — gás: C1 60 %, C2 15 %, C3 12 %, iC4 3 %, nC4 5 %,
  nC5 5 %; óleo: nC6 5 %, C7–C14 45 %, C15+ 50 % (em massa) — é uma suposição para começar, não um dado: troque-a pela
  composição dos fluidos da sua bacia.

## Passo a passo

1. Aba **Migração**: **Modelo ou mapa** — uma seção, um modelo 3D ou *Um único mapa de profundidade*.
2. Para um modelo: o **carreador**, a **razão net/gross**, a **saturação de água irredutível**, a **porosidade** (a do
   próprio modelo no topo do carreador, ou **fixa**), o **espaçamento dos nós** do topo do carreador (*o da
   superfície*, ou uma distância), o número de **passos de migração** e, numa seção, a sua **largura** (os volumes são
   os de uma faixa dessa largura).
3. Para um único mapa: o **mapa de profundidade**, a **carga** (kg/m²) e a sua **fração de óleo**, a **espessura** e a
   **porosidade** do carreador, a **temperatura do fundo do mar**, o **gradiente de temperatura** e a **lâmina
   d’água**.
4. **Composição do gás e do óleo gerados**: uma linha por componente com a sua parte do gás e do óleo (% em massa).
   **Seus pseudocomponentes**: um nome, uma massa molar e uma densidade relativa; eles passam a aparecer entre os
   componentes.
5. **Óleo ou gás**: a incerteza do gás da carga (σ log-normal), da temperatura (°C) e o número de amostras da
   probabilidade de gás.
6. **Salvar e calcular**. Um modelo roda antes a sua história 2D ou 3D (alguns segundos por coluna), depois a
   migração. O resumo lista as acumulações — posição, fase, coluna, óleo e gás na superfície, densidade API, RGO e
   probabilidade de gás —, a massa expulsa para o carreador, a retida nas trapas e a perdida para fora do modelo, e os
   avisos.
7. Nos dois painéis: o **mapa** das áreas de drenagem (cores claras), os caminhos de fluxo, as acumulações (óleo em
   verde, gás em vermelho, numeradas a partir da maior) e os caminhos de derrame; a **seção** do carreador com as suas
   acumulações; ou a **envoltória de fases** de uma acumulação (escolha o número). Mova o controle de **idade** pelos
   passos; **Salvar o gráfico…** grava em PDF, DXF, SVG ou PNG. **Exportar as acumulações (CSV)…** grava a tabela.

## Como funciona

* **Componentes.** Do metano ao n-hexano, a temperatura e a pressão críticas, o fator acêntrico e a massa molar da
  compilação DIPPR (como tabelada por Smith, Van Ness & Abbott) e as densidades relativas do líquido da tabela da GPA.
  Um grupo mais pesado é caracterizado pela massa molar M e pela densidade relativa γ: o ponto de ebulição normal por
  Riazi & Daubert (1980), M = 4,5673·10⁻⁵·Tb^2,1962·γ^−1,0164 (Tb em °R), depois a temperatura e a pressão críticas e
  o fator acêntrico por Kesler & Lee (1976). O C7–C14 de fábrica é o grupo de número de carbono C10 de Katz &
  Firoozabadi (1978); o C15+ tem M = 340 e o γ de Søreide (1989).
* **Equação de estado.** Peng & Robinson (1976), com o κ(ω) de 1978 para componentes pesados, regra de mistura de van
  der Waals e coeficientes de interação binária (zero se não forem dados). A estabilidade de uma mistura é testada
  pela distância ao plano tangente de Michelsen (1982) a partir de uma fase de teste do lado do vapor e outra do lado
  do líquido, começando dos valores K de Wilson; uma mistura instável é dividida por substituição sucessiva com a
  equação de Rachford–Rice. Uma fase única é líquido abaixo da temperatura pseudocrítica de Li (1971) e gás acima. As
  massas específicas levam a translação de volume de Péneloux (1982), ajustada à densidade relativa de cada
  componente, que não muda as fases. A água é uma terceira fase que não leva hidrocarboneto.
* **Na superfície.** Cada fase vai ao tanque por flash (101,325 kPa, 15,56 °C, um estágio): o volume do óleo pelas
  densidades dos componentes misturadas idealmente, a densidade API 141,5/γ − 131,5, o gás como gás ideal; daí RGO,
  razão condensado–gás e fatores volume de formação. Viscosidades: óleo por Beggs & Robinson (1975), gás por Lee,
  Gonzalez & Eakin (1966).
* **Probabilidade de gás.** Monte Carlo sobre os componentes leves da carga (escalados de forma log-normal) e a
  temperatura (normal): a fração de flashes em que o gás ocupa mais volume que o óleo na trapa.
* **Caminhos de fluxo.** O topo do carreador é um conjunto de nós — uma malha sobre um modelo 3D (a sua superfície de
  profundidade amarrada aos poços, movida no tempo pelo soterramento das colunas) ou pontos ao longo de uma seção. De
  cada nó o petróleo vai ao vizinho na subida mais íngreme (oito vizinhos, dois numa linha): o método do caminho de
  fluxo (*ray tracing*; Sylta 1991; Hantschel & Kauerauf 2009). Um nó mais alto que todos os vizinhos é a crista de
  uma trapa; cada nó pertence à área de drenagem da crista a que o seu caminho chega. Uma crista na borda do modelo
  deixa o petróleo sair.
* **Carga.** O que as rochas geradoras expulsam entre dois passos de migração chega ao carreador na vertical, acima de
  onde foi expulso, naquele passo. O que foi expulso antes da deposição do carreador é contado à parte (um aviso).
* **Enchimento e derrame.** Uma trapa guarda, entre a crista e o ponto de derrame (a saída mais rasa pela borda da
  sua área de drenagem), para cada nó acima da profundidade de derrame a coluna (no máximo a espessura do carreador) ×
  a área do nó × porosidade × net/gross × (1 − saturação de água irredutível). O seu petróleo passa por flash na
  pressão e na temperatura da crista; além da capacidade, o óleo derrama primeiro e o gás fica (Gussow 1954), para a
  trapa além do ponto de derrame. Duas trapas cheias que derramam uma na outra pela mesma sela viram uma só, que enche
  mais para baixo até o seu próprio ponto de derrame. Em cada passo as trapas são achadas de novo na estrutura daquela
  idade, e cada acumulação volta à sua crista anterior. A massa fecha: tudo o que foi carregado está nas acumulações
  ou saiu do modelo.
* **Um único mapa.** O mesmo num mapa de profundidade, com carga uniforme ou em mapa, pressão hidrostática e
  temperatura linear.

## O que foi verificado

* **Caracterização**: Kesler & Lee dão ao n-heptano 539,9 K, 26,6 bar e ω 0,339 contra 540,2 K, 27,4 bar e 0,350;
  Riazi & Daubert dão o seu ponto de ebulição a 3 %.
* **Equação de estado**: a pressão de vapor do propano a 300 K sai 0,9988 MPa contra 0,9976 MPa medidos; com a
  translação de volume, propano, n-pentano e n-hexano líquidos a 20 °C ficam a 0,4 % das suas massas específicas
  (500, 626 e 659 kg/m³); um flash de metano–butano conserva cada componente e iguala as fugacidades a 10⁻⁸; a
  solução da cúbica dá as raízes de 200 cúbicas aleatórias.
* **O petróleo padrão** a 30 MPa e 100 °C é um óleo leve monofásico de 41 °API e RGO 181 sm³/sm³ cujo Bo (1,55) fica
  a 6 % da correlação de Standing; a 15 MPa ele se divide em óleo e gás; a sua envoltória põe a linha de bolha em
  22–26 MPa entre 80 e 300 °C. Beggs & Robinson dão 1,79 mPa·s para um óleo morto de 35 °API a 200 °F; Lee, Gonzalez
  & Eakin dão ao metano 0,0116 mPa·s a 300 K.
* **Capacidade**: um domo paraboloide guarda, até o meio das bordas, π·a·R⁴/2 a 0,01 %.
* **Enchimento e derrame**: na estrutura ILLUSTRATIVE os três domos derramam de leste para oeste a 2721,5, 2607,1 e
  2505,1 m, o último para fora do mapa; com pouca carga cada um fica parcialmente cheio, com muita os três enchem até
  o ponto de derrame e o resto sai; uma carga rica em gás dá ao gás uma probabilidade maior; dois domos cheios sobre
  uma mesma sela viram uma trapa que enche abaixo da sela; a massa fecha a 10⁻¹³.
* **Ao longo do tempo na seção ILLUSTRATIVE** (carreador: o arenito reservatório, depositado a 66 Ma): uma acumulação
  em T1, crista a 3065 m, uma coluna de 74 m de óleo de 41 °API com RGO 164 sm³/sm³ e probabilidade de gás quase nula;
  a massa fecha em cada passo.
* **No modelo 3D ILLUSTRATIVE** o carreador mergulha 20–25 m/km para nordeste, mais que o flanco do anticlinal (cerca
  de 16 m/km): não há fechamento em 3D e o petróleo sai do bloco pelo canto sudoeste, enquanto ao longo da linha da
  seção o mergulho é só de cerca de 4 m/km e o anticlinal fecha. Um fechamento ao longo de uma linha não é
  necessariamente um fechamento em 3D.

## Por script

```python
s = prj.tempo_section_example()                            # ILLUSTRATIVE
s.set_migration(cell_m=250, steps=10)
for a in s.accumulations():
    print(a["id"], a["phase"], round(a["column_m"]), round(a["api"], 1), round(a["gor"]), a["p_gas"])
s.write_plot("acumulacoes.pdf", kind="migration_section", lang="pt")
s.write_plot("envoltoria.pdf", kind="pvt_envelope", accumulation=1, lang="pt")
mr = prj.migration_single_map(prj.migration_example_map(), charge=500.0, oil_fraction=0.7)
print(mr.mass_balance())
print(prj.pvt_flash({"C1": 0.5, "nC4": 0.5}, 5.0, 60.0))
print(prj.petroleum_properties(1000.0, 200.0, 30.0, 100.0)["api"])
```

## Limites e problemas comuns

* No método da trajetória de fluxo o petróleo sobe na vertical da geradora ao carreador e se move nele
  instantaneamente; os selos entre os dois, a percolação invasiva e o fluxo de Darcy pelas rochas, a capacidade do
  selo, as falhas e a biodegradação estão em *RockFace Tempo: migração pelas rochas, selos, falhas e biodegradação*
  (2.9.0).
* As trapas são achadas nos nós: um fechamento menor que o espaçamento dos nós se perde; escolha um espaçamento menor.
* Uma crista na borda do modelo vaza; uma estrutura que continua além da borda não é vista.
* A composição padrão é uma suposição; os coeficientes de interação binária são zero se não forem dados; um estágio
  na superfície.
* As acumulações de uma seção são as de uma faixa da largura da seção.
* A probabilidade de gás amostra só o gás da carga e a temperatura (a incerteza completa vem na 2.11.0).

## Cobertura

COVERAGE PMF1, PMF2, PMF3 (componentes, flash, propriedades na superfície, óleo contra gás), PMG1, PMG2 e PMG9
(migração por caminho de fluxo com áreas de drenagem, acumulações, migração num único mapa) — RockFace Tempo 2.8.0.
