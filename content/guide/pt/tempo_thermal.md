# RockFace Tempo: temperatura e maturação

## Para que serve

A **história térmica** acompanha a temperatura de cada camada de um modelo 1D desde a deposição até hoje e, com
ela, a **maturação** da matéria orgânica, medida pela reflectância de vitrinita (%Ro). Ela responde quando uma
rocha geradora entrou na janela de óleo e onde está hoje, e é conferida com as temperaturas e reflectâncias medidas
no poço. A aba **Temperatura e maturação** oferece:

* o **fluxo de calor** na base dos sedimentos ao longo do tempo — por uma tabela, por um **mapa** do projeto lido no
  local do modelo ou pelo **modelo crustal de um rifte** — e um fator que o multiplica;
* a **temperatura da interface sedimento–água** ao longo do tempo;
* a **condução** transiente do calor pela coluna que compacta da história de soterramento, com os **valores térmicos
  das litologias**;
* a **reflectância de vitrinita** pelo EASY%Ro, ou por um modelo de reações paralelas próprio;
* os **dados de calibração** (temperaturas e reflectâncias medidas), o desajuste e a **calibração do fluxo de
  calor**;
* os gráficos: a história de soterramento com **isotermas** ou com as **janelas de maturação**, a temperatura e a
  reflectância de hoje contra a profundidade com as medidas, o fluxo de calor no tempo, a temperatura e a maturação
  de um horizonte no tempo e a subsidência com o modelo de rifte.

## Antes de começar

* Um modelo 1D com a sua história de soterramento (*RockFace Tempo: a história de soterramento*) — ou a **bacia
  ILUSTRATIVA**, cujo modelo já tem um rifte a 130 Ma, a temperatura da interface no tempo e medidas ILUSTRATIVAS no
  ILLUSTRATIVE-T1.
* A aba **Litologias** mostra os valores térmicos de cada litologia: a condutividade do sólido a 20 °C, o calor
  específico e o calor radiogênico. As litologias do projeto recebem os valores medidos; uma litologia sem eles usa
  valores típicos e recebe um aviso.

## Passo a passo

1. Aba **Temperatura e maturação**: escolha o **modelo**; a história térmica é calculada na hora.
2. **Fluxo de calor na base dos sedimentos**, **Por**:
   * **uma tabela** — uma linha por idade (Ma) com o fluxo em mW/m²; uma linha é constante, várias são uma
     tendência;
   * **o modelo crustal de um rifte** — o **fator de estiramento β**, a **idade do rifte** e o **fluxo de calor
     radiogênico da crosta**; **Ajustar β à subsidência** acha o β cuja subsidência melhor reproduz a subsidência
     tectônica da história de soterramento depois do rifte;
   * **um mapa do projeto** — um grid de fluxo de calor (mW/m²), lido no local do modelo.

   O **fator** multiplica o fluxo escolhido (1 o deixa como está).
3. **Temperatura da interface sedimento–água**: uma linha por idade com °C (uma constante é uma linha).
4. **Dados de calibração**: uma linha por medida — o **tipo** (temperatura ou vitrinita), o **TVDSS** em metros, o
   **valor** e a sua **incerteza** (vazia: 5 °C para temperatura, 10 % do valor para reflectância). **Importar
   CSV…** lê um arquivo com as colunas kind, depth_m, value e, se quiser, sigma e note.
5. **Salvar e calcular**. O resumo dá o fluxo de calor e a temperatura da interface hoje, a temperatura e o %Ro de
   cada horizonte e, para cada tipo de medida, o número de pontos, a diferença média (modelo menos medida) e a raiz
   da média dos quadrados.
6. **Calibrar o fluxo de calor**, **pelo fator** ou **pelo β do rifte**: o valor que torna o desajuste mínimo é
   achado e salvo; o resumo mostra antes e depois.
7. Escolha os **gráficos** nos dois painéis e **Salvar o gráfico…** (PDF, DXF, SVG ou PNG). **Exportar as
   temperaturas (CSV)…** grava o fluxo de calor, a temperatura da interface e a temperatura e o %Ro de cada
   horizonte a cada passo de tempo.

## Como funciona

* **Condução.** As células da história de soterramento se movem e compactam com o sedimento, então o soterramento
  é levado pelas próprias células. A cada passo de tempo a equação do calor é resolvida de forma implícita pela
  coluna: cada célula troca calor com as vizinhas pela condutância 1/(h₁/2k₁ + h₂/2k₂), a do topo com a interface, e
  o fluxo de calor entra pela célula da base; o calor radiogênico das células é somado. Uma célula recém-depositada
  começa na temperatura da interface.
* **Propriedades de uma célula.** O sólido e a água se misturam pela porosidade φ: a condutividade pela média
  geométrica ks^(1−φ)·kw^φ (água 0,62 W/m/K), a capacidade térmica por volume e o calor radiogênico pelas médias
  aritméticas (água 4180 J/kg/K). A condutividade do sólido muda com a temperatura por Sekiguchi (1984), que dá o
  valor a 20 °C, baixa os bons condutores (e sobe um pouco os maus) quando esquentam.
* **Valores térmicos das litologias de fábrica**, cada um com a sua fonte: condutividade do folhelho 1,5, do chalk
  3,6, do arenito 5,0, da halita 6,5 e do embasamento 3,1 W/m/K (Robertson 1988, USGS Open-File Report 88-441; Fuchs
  2013; AAPG Search and Discovery 98004; Norden & Förster 2006, AAPG Bulletin 90); calor específico do quartzo, da
  calcita e da halita de Robie & Hemingway (1995, USGS Bulletin 2131); calor radiogênico das formações da Bacia
  Dinamarquesa (Fuchs 2018, Geothermics 76). São valores de partida: as medidas da bacia os substituem.
* **O rifte** (McKenzie 1978, com a litosfera de Parsons & Sclater 1977): a litosfera é estirada por β na idade do
  rifte e esfria depois; o seu fluxo de calor é
  q(t) = (k·Tm/a)·[1 + 2·Σₙ (β/(nπ))·sin(nπ/β)·exp(−n²t/τ)], com a = 125 km, Tm = 1333 °C, k = 3,138 W/m/K e
  τ = a²/(π²κ) ≈ 63 Ma; antes do rifte vale k·Tm/a = 33,5 mW/m². O fluxo radiogênico da crosta é somado, dividido
  por β depois do rifte. O mesmo modelo dá a subsidência: a subsidência sin-rifte e a subsidência térmica
  E0·(β/π)·sin(π/β)·(1 − exp(−t/τ)), E0 ≈ 3,2 km (Allen & Allen 2013, cap. 3).
* **Reflectância de vitrinita pelo EASY%Ro** (Sweeney & Burnham 1990): vinte reações paralelas de primeira ordem com
  A = 10¹³ s⁻¹ e energias de ativação de 34 a 72 kcal/mol, cujos pesos somam 0,85; a conversão F dá
  %Ro = exp(−1,6 + 3,7·F), de 0,20 % (fresca) a 4,69 %. Um modelo próprio (outro fator de frequência, energias, pesos
  e lei de Ro, com a sua fonte) é integrado do mesmo jeito, por script.
* **As janelas** (Peters & Cassa 1994): imaturo abaixo de 0,6 %Ro, óleo inicial 0,6–0,65, pico do óleo 0,65–0,9,
  óleo tardio 0,9–1,35, gás acima.
* **O desajuste e a calibração.** Cada medida é comparada com o modelo de hoje na sua profundidade; as temperaturas
  contam pela sua incerteza, as reflectâncias em logaritmo pela delas, e o custo é a média dos quadrados dos resíduos
  normalizados. A calibração acha o fator (0,2–3) ou o β (1–20) que o torna mínimo.
* **Temperaturas de fundo de poço.** Registradas logo depois da perfuração, são mais frias que a rocha; por script,
  `rf.tempo.thermal.horner(tempos, temperaturas, circulação)` as extrapola pelo gráfico de Horner (Dowdle & Cobb
  1975) até a temperatura da formação, que então entra nos dados de calibração.

## O que foi verificado

* **Condução estacionária** por uma coluna em camadas com calor radiogênico contra a solução exata, a temperatura
  da superfície mais a integral de q(z)/k(z) na profundidade: a 0,02 °C.
* **Condução transiente** depois de uma mudança brusca da temperatura da superfície contra a solução da função erro
  de um semiespaço: a 0,3 °C depois de 0,1 Ma.
* **EASY%Ro** contra um resolvedor de EDO adaptativo independente das mesmas reações (a 0,0001 %Ro) e contra a forma
  fechada a temperatura constante; a janela de óleo (0,6 %Ro) perto de 100 °C a 1,5 °C/Ma, como esperado.
* **O rifte**: o fluxo de calor antes do rifte e muito depois dele vale 33,5 mW/m²; a subsidência térmica é igual à
  sua fórmula; um β de 2,7 é achado de volta pela própria subsidência.
* **A bacia ILUSTRATIVA**: as medidas foram tiradas de um fluxo de calor conhecido (fator 1) com erros de 3 °C e
  6 %. Desviado para o fator 0,7, a calibração o traz de volta a 1,03 e o desajuste cai cerca de cem vezes; a
  reflectância de cada horizonte nunca diminui no tempo.
* **O que os dados não dizem**: as temperaturas e reflectâncias de hoje restringem bem o fluxo de calor recente e
  pouco o antigo; na bacia ILUSTRATIVA, o β calibrado só por elas sai perto de 1,8 quando a verdade é 2,0. Ajustar β
  à subsidência é uma estimativa independente; na bacia ILUSTRATIVA, cuja lâmina d’água foi desenhada à mão e não
  por um rifte, ele dá 1,62 com RMS de 650 m — um RMS grande diz que a subsidência não é a de um rifte simples, e
  então β deve vir de outras evidências.

## Por script

```python
m = prj.tempo_example()                       # ILUSTRATIVO
m.set_thermal(heat_flow_mode="rift", rift={"beta": 2.0, "age_ma": 130.0, "q_crust": 25.0},
              swit=[[130, 25], [66, 8], [0, 4]])
th = m.thermal()
print(th.horizon("Top Salt")[1][-1])          # %Ro do Top Salt hoje
print(th.misfit()["by_kind"])                 # n, viés e RMS de cada tipo de medida
m.set_thermal(hf_scale=0.8)
print(m.calibrate_heat_flow())                # o fator antes e depois, os desajustes
print(m.fit_rift())                           # β pela subsidência
m.write_plot("isotermas.pdf", kind="burial_temperature")
m.write_plot("maturacao.svg", kind="maturity", lang="pt")
m.write_thermal_csv("termica.csv")
```

## Limites e problemas comuns

* A história é a de um ponto (1D); a história térmica ao longo de uma seção vem na 2.6.0 e sobre mapas na 2.7.0.
* O fluxo de calor é dado na base dos sedimentos; o embasamento abaixo não entra na condução, então o efeito de
  cobertor da sedimentação rápida age só dentro dos sedimentos.
* A condutividade da água e as capacidades térmicas não mudam com a temperatura; a condutividade do sólido muda.
* Só o EASY%Ro vem de fábrica. Recalibrações posteriores (como Burnham 2019) entram como modelo próprio, por script,
  com os valores publicados em mãos.
* Um ponto de calibração abaixo da célula mais funda ou acima do fundo do mar fica de fora e é contado num aviso.

## Cobertura

COVERAGE PMB2 (propriedades térmicas das litologias), PMC3 (fluxo de calor no tempo: constante, tendências, mapas),
PMC4 (modelo crustal de um rifte), PMC5 (temperatura da interface sedimento–água), PMC6 (condução transiente), PMD1
(dados de calibração com estatística), PMD2 (EASY%Ro), PMD3 em parte (outros modelos de vitrinita, entrados pelo
usuário), PMD4 (calibração do fluxo de calor) — RockFace Tempo 2.3.0.
