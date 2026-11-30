# RockFace Tempo: a história de soterramento

## Para que serve

A **história de soterramento** mostra a que profundidade cada camada de um modelo 1D esteve ao longo do tempo: os
sedimentos descompactados até a espessura que tinham quando foram depositados, as seções que a erosão removeu depois,
a lâmina d’água sobre o fundo do mar e a subsidência do embasamento. É a base de tudo o que vem depois — temperatura e
maturação (2.3.0), pressão (2.4.0), geração e expulsão (2.5.0). A aba **História de soterramento** oferece:

* a **paleobatimetria** e o **nível do mar** do modelo ao longo do tempo, em tabelas de idade e metros;
* a história calculada a partir da coluna atual, com o **ajuste** de cada camada e o **soterramento máximo** de cada
  horizonte;
* dois **gráficos lado a lado**, cada um escolhido à parte: o gráfico de soterramento, a coluna hoje, um horizonte ao
  longo do tempo e a subsidência (total, tectônica e lâmina d’água) — salvos em PDF, DXF, SVG ou PNG;
* as profundidades dos horizontes ao longo do tempo num arquivo **CSV**.

## Antes de começar

* Um modelo 1D com litologia e idades de deposição em todas as camadas, e as suas erosões e hiatos (*RockFace Tempo:
  litologias e o modelo de bacia*) — ou a **bacia ILUSTRATIVA**, cujo modelo em ILLUSTRATIVE-T1 já tem paleobatimetria
  de 130 Ma até hoje.

## Passo a passo

1. Aba **História de soterramento**: escolha o **modelo**. A história é calculada na hora com os ajustes guardados nele.
2. **Paleobatimetria**: uma linha por idade em Ma com a lâmina d’água em metros; **+** acrescenta uma linha e **−**
   remove a selecionada. Entre duas linhas a profundidade é interpolada linearmente; antes da mais antiga e depois da
   mais nova ela fica constante. Com a tabela vazia, a lâmina d’água de hoje vale para toda a história.
3. **Nível do mar**: a altura do mar acima do nível de hoje em cada idade (negativa quando estava mais baixo). Com a
   tabela vazia ele fica no nível de hoje.
4. **Passo de tempo** (Ma) e **espessura da célula** (m): a história é calculada a cada passo de tempo e em todas as
   idades do modelo (início e fim de cada deposição e erosão); cada camada é cortada em células de cerca dessa
   espessura. As **densidades do manto** e **da água** são as da subsidência tectônica.
5. **Salvar e calcular**. O resumo abaixo do botão diz quantas camadas foram ajustadas à espessura atual e a que
   profundidade máxima cada horizonte já esteve abaixo da superfície do sedimento, e quando; um aviso aparece se a
   lâmina d’água de hoje não bate com a profundidade do fundo do mar no poço.
6. Escolha os **gráficos**: o primeiro painel começa com o gráfico de soterramento, o segundo com a coluna hoje; o
   segundo pode ficar vazio. **Abaixo da superfície do sedimento** desenha o soterramento em profundidade abaixo do fundo
   do mar em vez de TVDSS; para um horizonte ao longo do tempo, escolha o horizonte. **Salvar o gráfico…** grava PDF,
   DXF, SVG ou PNG.
7. **Exportar as profundidades (CSV)…** grava uma linha por passo de tempo: a idade, o nível do mar, a lâmina d’água,
   o fundo do mar, todos os horizontes em TVDSS e a subsidência tectônica.

## Como funciona

* **Células de sólido constante.** Cada camada é cortada em células; uma célula guarda para sempre a sua espessura de
  *sólido* — grãos não são criados nem destruídos. A espessura dela em qualquer momento é o sólido dividido por 1 − φ,
  com φ a porosidade dada pela lei da litologia (Athy 1930, com os coeficientes de Sclater & Christie 1980) na
  profundidade do meio da célula abaixo da superfície do sedimento.
* **Deposição e erosão.** Uma camada é depositada de modo uniforme em sólido do início ao fim da sua idade de
  deposição, a célula de baixo primeiro; uma seção erodida é depositada depois da camada abaixo dela e removida de cima
  para baixo durante a erosão.
* **Compactação irreversível.** A porosidade segue o soterramento mais profundo que a célula já teve, não a
  profundidade atual: uma rocha soerguida pela erosão guarda a porosidade de quando esteve mais funda (Hantschel &
  Kauerauf 2009, cap. 2 e 3).
* **O sólido é encontrado, não dado.** O que se conhece é a espessura atual de cada camada e a espessura de cada seção
  erodida quando a erosão começou. A história é rodada para a frente e o sólido de cada camada corrigido pela razão
  entre a espessura desejada e a modelada até cada camada ser reproduzida a 1 mm — a descompactação clássica de Sclater
  & Christie (1980) e Allen & Allen (2013), feita para a frente para respeitar a compactação irreversível e a erosão.
* **Profundidades.** TVDSS, metros abaixo do nível do mar de hoje, positivo para baixo: a superfície do sedimento fica
  na lâmina d’água menos o nível do mar da época.
* **Subsidência tectônica** (isostasia de Airy; Steckler & Watts 1978; Allen & Allen 2013, eq. 9.30): a profundidade
  que o embasamento teria só sob água, Y = S·(ρm − ρb)/(ρm − ρw) + Wd − ΔSL·ρm/(ρm − ρw), com S a espessura de
  sedimento descompactada, ρb a sua densidade total média, Wd a lâmina d’água e ΔSL o nível do mar; ρm 3300 e
  ρw 1030 kg/m³ por padrão.

## O que foi verificado

* **Descompactação contra a integral em forma fechada.** Uma camada de folhelho de 1000 m entre 1000 e 2000 m abaixo
  do fundo do mar guarda o sólido dado pela integral de 1 − φ0·e^(−c·z) nas suas profundidades; depositada sozinha na
  superfície, ela deve ter a espessura h0 com o mesmo sólido, encontrada de forma independente por busca de raiz:
  cerca de 1300 m. A história dá esse valor a 0,2 %.
* **Irreversibilidade.** Sob 600 m de uma seção depois erodida, a camada abaixo compacta; removida a seção, ela guarda
  a espessura e a porosidade até ser soterrada mais fundo de novo; hoje ela tem exatamente a espessura do poço.
* **Conservação.** Em todo momento o sólido das células presentes é igual ao sólido depositado e ainda não erodido.
* **Airy.** Com uma rocha que não compacta (porosidade 30 %, densidade de grão 2650), a subsidência tectônica é igual à
  fórmula à mão até o micrômetro, e sem sedimento ela é a lâmina d’água corrigida pelo nível do mar.
* **A bacia ILUSTRATIVA**: todas as camadas reproduzidas hoje a 1 mm; Top Oligocene 300 m abaixo da superfície do
  sedimento a 20 Ma, sob a seção erodida entre 20 e 15 Ma, e na superfície a 15 Ma.

## Por script

```python
m = prj.tempo_example()                      # ILUSTRATIVO
m.set_settings(pwd=[[0, 1800], [23, 1600], [66, 1200], [113, 50]], sea_level=[], dt_ma=0.5)
h = m.burial()
for f in h.fit:
    print(f["layer"], f["wanted_m"], f["model_m"])
print(h.max_burial("Top Salt"))              # (idade em Ma, metros abaixo da superfície do sedimento)
print(h.depth_of("Top Albian")[h.at(66.0)])  # TVDSS a 66 Ma
m.write_plot("soterramento.pdf", kind="burial", below_seafloor=True)
m.write_plot("subsidencia.svg", kind="subsidence", lang="pt")
m.write_burial_csv("soterramento.csv")
```

## Limites e problemas comuns

* A história é a de um ponto (1D); o soterramento ao longo de uma seção vem na 2.6.0 e sobre mapas na 2.7.0.
* A compactação depende só da profundidade (compactação mecânica pela lei de porosidade); a compactação pela tensão
  efetiva e a sobrepressão vêm com a pressão na 2.4.0, e a compactação química depois.
* Uma camada sem litologia ou sem idades interrompe o cálculo e é nomeada no resumo; uma linha ruim numa tabela (uma
  letra, uma idade negativa) é avisada, não salva.
* As idades do modelo são sempre calculadas, qualquer que seja o passo de tempo; um passo menor desenha curvas mais
  suaves entre elas e segue mais de perto o soterramento máximo, por isso muda pouco o resultado.

## Cobertura

COVERAGE PMA8 (paleobatimetria e nível do mar ao longo do tempo), PMC1 (descompactação e história de soterramento),
PMC2 (subsidência tectônica), PMJ1 (gráficos de soterramento, profundidade e tempo), PMJ2 (o visualizador 1D com as
entradas e dois gráficos lado a lado) — RockFace Tempo 2.2.0.
