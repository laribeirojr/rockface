# RockFace Tempo: migração pelas rochas, selos, falhas e biodegradação

## Para que serve

A trajetória de fluxo num carreador (*RockFace Tempo: migração, acumulações e as fases do petróleo*) responde para
onde vai o petróleo uma vez dentro do carreador. Esta página trata de tudo em volta: como o petróleo sai da rocha
geradora e atravessa as rochas acima dela, que altura de coluna um selo segura antes de o petróleo rompê-lo, quais
falhas param o fluxo e quais o deixam passar, o que as bactérias fazem ao óleo de um reservatório frio e onde foi
parar cada quilograma expulso. A aba **Migração** dá, numa seção ou num modelo 3D:

* quatro **métodos**: a trajetória de fluxo no carreador, a **percolação invasiva** por todas as células, o **fluxo
  de Darcy** por todas as células e o **híbrido** dos dois (percolação nas rochas permeáveis, Darcy nas fechadas);
* a **pressão capilar de entrada** de cada rocha a partir da sua permeabilidade e a **altura de coluna** que cada
  selo segura — acima dela o petróleo vaza pelo selo (o gás primeiro);
* **falhas** desenhadas como traços no projeto, cada uma aberta, fechada ou selante pela argila arrastada para dentro
  dela (a **razão de argila de falha**, SGR), com a pressão de entrada que daí resulta;
* a **biodegradação** das acumulações mais frias que 80 °C, componente por componente, de modo que o grau API cai, e
  a esterilização dos reservatórios que já foram mais quentes;
* o **rastreamento das rochas geradoras**: quanto de cada acumulação veio de cada geradora;
* o **balanço de massa** por componente e por geradora: carregado, nas acumulações, retido nas trajetórias, fora do
  modelo, vazado pelo selo, biodegradado;
* uma figura da **saturação de petróleo das células** ao longo de uma seção (ou da coluna de petróleo de cada coluna
  de um modelo 3D) e o **balanço de massa** em barras, ambos também em CSV.

## Antes de começar

* Uma **seção** ou um **modelo 3D** com rocha geradora, como para a trajetória de fluxo. **Criar a seção ILLUSTRATIVE
  com uma janela no sal** grava uma inventada: a seção ILLUSTRATIVE T2–T1–T5 com o sal trocado por arenito entre 6 e
  10 km — uma janela pela qual a geradora sob o sal carrega o arenito acima — e uma falha ILLUSTRATIVE a leste de T1,
  selante pela argila de falha, com rejeito de 150 m.
* Para as falhas: seus **traços** no projeto (objetos do tipo falha, linhas em planta, desenhados ou importados em
  *RockFace Tempo: o modelo da terra, poços e estratigrafia*).
* As permeabilidades do modelo de pressão (*RockFace Tempo: pressão, porosidade e permeabilidade*): delas vêm as
  pressões de entrada, as alturas de coluna e o fluxo de Darcy.

## Passo a passo

1. Aba **Migração**, **Modelo ou mapa**: a seção ou o modelo 3D.
2. **Método**: *trajetória de fluxo no carreador* (o padrão), *percolação invasiva*, *fluxo de Darcy* ou *híbrido*.
3. **Selo do carreador**: por padrão a camada de cima; sua **pressão de entrada** *da sua permeabilidade*, ou um valor
   em MPa. **Carreador a partir de (híbrido)**: a permeabilidade acima da qual uma rocha é carreador no método híbrido
   (0,1 mD por padrão).
4. **Biodegradação**: ligada ou desligada, a temperatura acima da qual ela para (80 °C) e o **fluxo** a 40 °C e
   abaixo (10⁻⁴ kg por m² de contato óleo–água por ano, por padrão).
5. **Falhas**: **+** acrescenta uma linha; escolha o traço, sua propriedade (*aberta*, *fechada*, *argila de falha*),
   seu rejeito (m) e, se souber, sua razão de argila de falha (%); em branco, a razão vem das camadas sobre o rejeito.
6. **Salvar e calcular**. O resumo acrescenta, para cada acumulação, o que limita sua coluna (ponto de derrame, selo,
   falha selante ou não cheia), sua biodegradação (ativa, esterilizada, quente demais, desligada, não é reservatório)
   e quanto veio de cada geradora; e as massas retidas nas trajetórias, vazadas pelo selo e biodegradadas.
7. Nos painéis: **Células: saturação de petróleo** (nos métodos de percolação, Darcy e híbrido) e **Balanço de massa
   por componente e fonte**, ao lado do mapa, da seção e da envoltória de fases. **Exportar o balanço de massa
   (CSV)…** grava a tabela por componente.

## Como funciona

* **Pressão de entrada de uma rocha.** A pressão capilar de que o petróleo precisa para entrar numa rocha molhável à
  água, a partir da sua permeabilidade k (mD): Pe = 9·k^−0,5 psi para k acima de 0,00033 mD e 100·k^−0,2 psi abaixo —
  a correlação de Djaouti, Egermann & Hennebelle (2013), que segue Thomas, Katz & Tek (1968) nas rochas fechadas. Ela
  foi medida com gás e água em laboratório (tomada como 0,072 N/m) e é escalada para o reservatório pela tensão
  interfacial entre o petróleo e a água: 0,025 N/m para óleo e 0,050 N/m para gás por padrão, misturadas pela parte
  do volume que é gás (Schowalter 1979). Nas células a saturação segue Brooks & Corey (1964), Pc = Pe·Sw*^(−1/λ) com
  λ 2, e a permeabilidade relativa do petróleo (S/(1 − Swi))².
* **Alturas de coluna e ruptura do selo (trajetória de fluxo).** Um selo de pressão de entrada Pe segura uma coluna
  de Pe/((ρw − ρ)·g) sob a crista de uma trapa, ρ a densidade média do seu petróleo. Quando essa altura vem antes do
  ponto de derrame, a trapa é limitada pelo selo: o petróleo em contato com o selo — a capa de gás primeiro — vaza por
  ele e o óleo fica; quando o ponto de derrame vem antes, o óleo derrama e o gás fica (Sales 1997). A permeabilidade
  do selo é a da sua célula mais fechada na coluna naquele momento.
* **Falhas.** Num ponto de uma falha a **razão de argila de falha** é a fração de argila das rochas que passaram por
  ele: a fração volumétrica de argila de cada camada vezes sua espessura numa janela da altura do rejeito, sobre o
  rejeito (Yielding, Needham & Freeman 1997). O modelo tem o traço e um rejeito, não o plano da falha, então a janela
  é centrada na profundidade do ponto e lida nas colunas dos dois lados. A pressão de entrada da rocha de falha é
  FZP = 10^(SGR/27 − C) bar, C 0,5 acima de 3,0 km de soterramento, 0,25 até 3,5 km e 0 mais fundo (Bretan, Yielding &
  Jones 2003). Uma ligação que cruza uma falha fechada é cortada; numa falha selante o petróleo só passa quando sua
  pressão de empuxo ali excede a FZP — no topo do carreador as trajetórias param na falha, um fechamento contra a
  falha é uma trapa, e ele derrama através da falha na profundidade da sela mais a coluna que a FZP segura.
* **Percolação invasiva.** As células das colunas ligam-se uma sobre a outra e lado a lado com as células da mesma
  camada nas colunas vizinhas. O petróleo de um aglomerado conectado está em repouso: sua pressão capilar à
  profundidade z é C − Δρ·g·z, então a próxima célula em que entra é a de menor Pe + Δρ·g·z (Wilkinson 1984;
  Carruthers 2003): primeiro as rasas e grossas. Cada célula de um aglomerado guarda a saturação da sua pressão
  capilar (pelo menos uma residual de 0,02, o que uma trajetória retém), então um aglomerado sob um selo enche de cima
  para baixo. C sobe até o aglomerado conter seu petróleo. O que passa de um ponto de derrame, rompe um selo ou cruza
  uma falha segue como um aglomerado próprio; o que chega à superfície dos sedimentos ou a um carreador na borda do
  modelo sai do modelo.
* **Fluxo de Darcy.** Entre duas células F = T·kr(S)/μ·(Δρ·g·Δz + ΔPc + Δu): T a transmissibilidade k·A/d, μ a
  viscosidade do petróleo, Δu a diferença de sobrepressão da água, descontada a pressão de entrada de uma falha. Cada
  passo de migração é resolvido implicitamente (método de Newton nas saturações, com o passo de tempo cortado onde não
  converge) e a composição acompanha o volume. O petróleo expulso que uma célula fechada não comporta sobe para as
  células acima dela.
* **Híbrido.** Percolação nas células acima de *carreador a partir de* (0,1 mD), Darcy nas outras: o que o Darcy
  traz a um carreador entra na sua percolação no mesmo passo; um aglomerado que chega a uma célula fechada para na
  pressão de entrada dela e o excesso entra nela, onde o Darcy o move.
* **Onde a carga entra.** Nos métodos de células a expulsão de cada geradora entra na célula acima dela se essa
  célula for carreador, senão na célula do topo da geradora; ela conta desde a primeira expulsão, antes ou depois da
  deposição do carreador.
* **Acumulações das células**: células conectadas com saturação de petróleo de 0,1 ou mais; seu petróleo passa por
  flash na pressão e temperatura da crista, como no carreador.
* **Biodegradação.** Uma acumulação mais fria que 80 °C perde petróleo no seu contato óleo–água (sua área): 10⁻⁴
  kg/m²/ano a 40 °C e abaixo, nada a 80 °C e proporcionalmente entre eles — os fluxos de 10⁻⁴ a 10⁻³ kg/m²/ano e o
  controle pela temperatura de Larter et al. (2006). Um reservatório que já esteve a 80 °C está esterilizado e não se
  degrada mais (Wilhelms et al. 2001). A perda leva os componentes pela suscetibilidade — propano e n-butano primeiro,
  depois n-pentano, n-hexano, i-butano, o grupo C7–C14 e o etano, pouco do C15+ e nada do metano (James & Burns 1984;
  Wenger et al. 2002).
* **Rastreamento e balanço.** Cada mol carrega a geradora que o expulsou; derrames, vazamentos, misturas e
  degradação movem todas as fontes igualmente. O balanço por componente e por fonte fecha em cada passo.

## O que foi verificado

* **Pressões de entrada**: as duas leis de Djaouti se encontram em 0,00033 mD (cerca de 495 psi); a pressão de
  entrada de um óleo é 1,51 MPa num folhelho de 10⁻⁴ mD, 6,0 MPa na halita (10⁻⁷ mD) e 0,1 kPa no arenito
  ILLUSTRATIVE. A envoltória de Bretan dá 10^0,5 bar com SGR 27 % acima de 3 km. Uma janela de 100 m sobre 40 m de
  folhelho (argila 0,6) tem SGR de 24 %.
* **Capacidade do selo**: um domo que fecha 400 m sob um selo de 0,3 MPa segura a coluna Pe/(Δρ·g) dentro de 2 %; o
  excesso vaza, mais rico em metano do que o que fica; sem o selo a coluna é maior e nada vaza.
* **Falhas**: num monoclinal cortado por uma falha selante as trajetórias param na falha, o bloco contra a falha vira
  trapa e derrama através da falha, abaixo da sela; uma falha fechada não deixa nada passar.
* **Biodegradação**: a massa removida é o fluxo × o fator de temperatura × a área × o tempo, exatamente; o metano é
  poupado, o propano some mais depressa que o C15+, o grau API cai; acima de 80 °C, ou desligada, nada se perde.
* **A seção ILLUSTRATIVE com janela no sal** (10 passos):
  * trajetória de fluxo — duas acumulações: em T1 (crista 3065 m, 23,5 Mt de óleo de 38 °API, biodegradado a 62 °C)
    e a leste da falha (crista 3185 m, 14,8 Mt); 18,3 Mt biodegradados, 29,8 Mt fora do modelo;
  * híbrido — o arenito guarda a acumulação de T1 (crista 3065 m, coluna de 64 m, 37,9 Mt) e uma pequena a leste da
    falha; 274 Mt ficam na geradora sob o sal, onde o fluxo de Darcy é lento;
  * Darcy — as mesmas duas acumulações no arenito (23,4 e 17,2 Mt);
  * percolação invasiva — a geradora, tratada só pela sua pressão de entrada, leva o óleo mergulho acima dentro dela
    mesma sob o sal (373 Mt ali); nada chega ao arenito pela janela;
  * todo método fecha sua massa a 10⁻¹⁵ em cada passo.
* **O modelo 3D ILLUSTRATIVE** (sal contínuo): o método híbrido mantém todo o petróleo sob o sal.

## Por script

```python
s = prj.migration_example_model()                          # ILLUSTRATIVE, com a janela no sal e a falha
for method in ("flowpath", "hybrid", "darcy"):
    s.set_migration(method=method, steps=8)
    print(method, {k: round(v / 1e9, 2) for k, v in s.mass_balance().items() if k != "error"})
    for a in s.accumulations():
        print("  ", a["id"], a.get("layer", ""), round(a["crest_m"]), round(a["column_m"]), a["limit"], a["bio"])
s.set_fault("ILLUSTRATIVE fault (migration)", mode="closed")
s.write_plot("cells.pdf", kind="migration_cells")
s.write_plot("balance.pdf", kind="migration_balance")
print(s.mass_balance(by="component"))
print(prj.entry_pressure(1e-4), prj.fault_entry_pressure(30.0, 2500.0))
```

## Limites e problemas comuns

* As células são as do modelo: a percolação nessa resolução enche uma célula do carreador ao longo da trajetória, e
  um selo fino ou um fechamento pequeno dentro de uma célula não é visto; refine as células (``cell_m`` do histórico)
  para ter detalhe.
* A percolação invasiva não conhece o tempo: uma geradora fechada com pressão de entrada uniforme comporta-se como
  carreador. O método híbrido deixa o fluxo de Darcy reter o petróleo nas rochas fechadas pelo tempo que de fato leva.
* O petróleo se move como uma fase nas células (densidade e tensão interfacial do flash do passo); a trajetória de
  fluxo separa óleo e gás nas trapas.
* Uma densidade e uma viscosidade por passo para todo o petróleo das células; a capacidade do selo usa a densidade
  média da trapa.
* As falhas têm traço e rejeito, não plano; a janela da argila de falha é centrada no ponto. A permeabilidade da
  falha é a das rochas dos dois lados (só a pressão de entrada é da falha).
* O fluxo da biodegradação, sua forma com a temperatura e as suscetibilidades dos componentes são hipóteses tiradas
  da literatura; a metanogênese e a lavagem por água não são modeladas.
* As bordas do modelo são abertas só aos carreadores; uma estrutura que continua além delas não é vista.

## Cobertura

COVERAGE PMG3 (percolação invasiva), PMG4 (fluxo de Darcy), PMG5 (híbrido), PMG6 (falhas na migração), PMG7 (alturas
de coluna e ruptura do selo), PMG8 (biodegradação por componente), PME7 (rastreamento das geradoras) e as
propriedades de falha de PMA7 — RockFace Tempo 2.9.0.
