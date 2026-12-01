# RockFace Tempo: incerteza, risco, calibração bayesiana e cenários

## Para que serve

Um modelo de bacia é feito de números que ninguém conhece exatamente: o fluxo de calor do passado, a espessura erodida
numa discordância, a cinética da rocha geradora. Uma execução dá uma resposta; a aba **Incerteza e risco** dá a faixa
de respostas que essas dúvidas permitem, e a chance de cada uma:

* **Parâmetros com distribuições** — o fluxo de calor, o fator de estiramento de um rifte, a temperatura do fundo do
  mar, uma espessura erodida, a espessura ou a litologia de uma camada, o COT, o IH e a cinética de uma geradora, a
  permeabilidade — cada um com uma distribuição dos seus valores possíveis.
* **Execuções de Monte Carlo e hipercubo latino** — o modelo rodado de novo e de novo com valores sorteados das
  distribuições; a estatística de cada resultado (P10, P50, P90), o que o controla (sensibilidade e tornado), a
  probabilidade de passar de um limiar e, em seções e modelos 3D, **mapas de risco**.
* **Risco de fluido** — a probabilidade de o petróleo ser gás, óleo, ou de não haver carga.
* **Calibração bayesiana** — os valores dos parâmetros que concordam com as temperaturas, refletâncias, pressões e
  porosidades medidas, com sua incerteza, por uma cadeia de Markov.
* **Cenários** — alternativas com nome sobre o mesmo modelo (outro fluxo de calor, colunas acopladas ou uma a uma,
  outro método de migração, outro modelo de refletância) rodadas e comparadas com o modelo como está.

## Antes de começar

* Um **modelo 1D**, uma **seção** ou um **modelo 3D** que rode (*RockFace Tempo: a história de soterramento* e as
  páginas seguintes); **Bacia ILUSTRATIVA**, na barra, grava modelos inventados com dados de calibração.
* Para os parâmetros da geradora e os resultados da geração: uma rocha geradora com COT, IH e cinética (*geração e
  expulsão*). Para a calibração: dados medidos no modelo (*temperatura e maturação*).
* Cada execução é uma execução completa do modelo: um modelo 1D leva cerca de um segundo, uma seção ou um modelo 3D
  muito mais (use **Colunas: cada coluna separada** para amostrá-los mais depressa).

## Passo a passo

1. Aba **Incerteza e risco**, **Modelo**: o modelo a estudar.
2. **Parâmetros**: **Sugerir parâmetros e resultados** preenche a tabela com um conjunto inicial; altere-o ou acrescente
   linhas com **+**: o parâmetro (por exemplo `heat_flow`, `erosion:Top Oligocene`, `kinetics:Base Salt`), a
   distribuição e seus números — as colunas são, por distribuição, *mínimo, moda, máximo* (triangular), *mínimo,
   máximo* (uniforme), *média, desvio padrão* e limites *mínimo, máximo* opcionais (normal), *P10, P90*
   (log-normal), *valor* (fixo); para uma litologia ou valores com pesos, a última coluna como `shale:2; sandstone:1`.
3. **Resultados**: marque o que acompanhar — a temperatura ou a refletância de hoje num horizonte, a temperatura
   máxima, o soterramento máximo, a sobrepressão; a taxa de transformação de uma geradora, o óleo e o gás expulsos, o
   início e o pico da expulsão; o fluido no topo de um reservatório (`gas:`, com API e RGO); o desajuste da calibração.
4. **Execuções**: o número de execuções, **Hipercubo latino** ou **Monte Carlo**, a semente (a mesma semente dá as
   mesmas execuções), para seções e modelos 3D as colunas e **Rodar a migração em cada execução**, os processos;
   **Rodar a incerteza**. O resumo lista P10, P50 e P90 de cada resultado ao lado da execução base; o painel desenha a
   distribuição de um resultado, a sensibilidade, as faixas de temperatura e refletância, a transformação no tempo, o
   mapa de risco (com o seu **limiar**) e o risco de fluido.
5. **Tornado (um parâmetro por vez)**: cada parâmetro no seu P10 e no seu P90, os demais com os valores do próprio
   modelo.
6. **Calibração**: os passos da cadeia e os do seu aquecimento; **Calibrar (bayesiano)** roda-a sobre os parâmetros
   numéricos de fluxo de calor, β, temperatura da interface, erosões, espessuras e permeabilidade. O painel desenha a
   distribuição a priori e a posteriori de cada parâmetro e a cadeia; **Adotar a melhor amostra** ou **Adotar as
   medianas a posteriori** escrevem esses valores no modelo.
7. **Cenários**: **+** acrescenta um — o nome, o acoplamento das colunas, o método de migração, o modelo de
   refletância e seus valores (`heat_flow=1.15; erosion:Top Oligocene=500`); **Rodar e comparar os cenários**.
8. **Salvar os ajustes** guarda tudo no modelo; **Exportar a tabela (CSV)** grava as execuções, as variações, a cadeia
   ou a comparação.

## Como funciona

* **Parâmetros.** Cada execução muda uma cópia do modelo, nunca o modelo: `heat_flow` multiplica o fluxo de calor
  qualquer que seja o seu modo; `beta` dá o fator de estiramento do rifte (ao longo de uma seção ou num mapa os valores
  laterais são escalados pela mesma razão); `swit` desloca a temperatura da interface em todas as idades; `erosion` dá
  a espessura removida (perfis e mapas escalados pela mesma razão); `kinetics` desloca todas as energias de ativação
  da geradora — um erro de 1 kcal/mol nas energias é da ordem do que as cinéticas medidas carregam (Peters et al.
  2018); `perm` multiplica todas as permeabilidades.
* **Distribuições.** Triangular, uniforme, normal (truncada quando há limites), log-normal pelo seu P10 e P90 (o
  logaritmo normal com média (ln P10 + ln P90)/2 e desvio padrão (ln P90 − ln P10)/2,563), fixa, valores com pesos.
* **Amostragem.** O Monte Carlo sorteia cada valor ao acaso. O **hipercubo latino** corta a probabilidade de cada
  parâmetro em tantos estratos iguais quanto as execuções e toma um valor em cada, combinando os estratos ao acaso
  (McKay, Beckman & Conover 1979): a mesma dispersão com menos execuções.
* **Estatística.** P10 é o valor abaixo do qual ficam 10 % das execuções, P90 aquele abaixo do qual ficam 90 % (a
  convenção do resto do RockFace); a probabilidade de passar de um limiar é a fração das execuções acima dele, e num
  mapa ela é calculada em cada nó.
* **Sensibilidade.** A correlação de postos de Spearman entre cada parâmetro e o resultado nas execuções (Saltelli et
  al. 2008; Helton & Davis 2003): perto de ±1 o resultado acompanha o parâmetro; com n execuções, um valor abaixo de
  cerca de 2/√n é ruído. O tornado move um parâmetro por vez.
* **Fluido.** Num modelo 1D o óleo e o gás expulsos de cada execução, divididos em componentes como nos ajustes da
  migração, passam por um flash no topo do reservatório hoje: gás quando o vapor ocupa mais volume que o líquido. Em
  seções e modelos 3D, as acumulações da migração de cada execução dão o mesmo.
* **Calibração bayesiana.** A cadeia se move no espaço das probabilidades acumuladas dos parâmetros, onde a
  distribuição a priori é uniforme, de modo que a posteriori é a priori vezes a verossimilhança exp(−½ Σ r²) — r os
  resíduos dos dados de calibração divididos por suas incertezas, as refletâncias em logaritmo. Metropolis de passeio
  aleatório (Metropolis et al. 1953; Hastings 1970), refletido nos limites; o passo se adapta durante o aquecimento
  rumo a uma aceitação perto de 0,3 (Roberts, Gelman & Gilks 1997). O modo de quantificar a incerteza de um modelo de
  bacia segue Hantschel & Kauerauf (2009), cap. 7.
* **Cenários.** A base e cada cenário rodam com os mesmos resultados: os valores escritos numa cópia, o acoplamento
  (`1d` multi-1D, `2d`/`3d` acoplado), o método de migração e o modelo de refletância escolhidos por cenário.

## O que foi verificado

* **Distribuições**: a triangular, a normal truncada e a log-normal dão os percentis do SciPy; o P10 e o P90 da
  log-normal são os números dados e a sua mediana a média geométrica deles; valores com pesos 3:1 são escolhidos nessa
  proporção. O hipercubo latino põe exatamente uma de 25 execuções em cada um dos 25 estratos de cada parâmetro, e a
  mesma semente dá as mesmas execuções.
* **O amostrador**: num alvo gaussiano conhecido em duas dimensões (médias 0,3 e 0,6, desvios 0,05 e 0,1), a cadeia
  de 6000 passos recupera as médias dentro de 0,015 e os desvios dentro de 12 %, com aceitação entre 0,2 e 0,5.
* **Execuções**: com o fluxo de calor de 0,8 a 1,2 vez o do modelo, a temperatura da geradora cresce com ele em todas
  as execuções (ρ de Spearman = 1) e o seu COT não a move; P10, P50 e P90 são os percentis das execuções.
* **Bacia ILUSTRATIVA, 40 execuções de hipercubo latino dos parâmetros sugeridos** (dois processos, 29 s): a taxa de
  transformação da geradora hoje P10 27,7 %, P50 39,9 %, P90 55,0 % (a execução base 40,5 %); a sua refletância
  P10–P90 0,51–0,61 %Ro, com probabilidade de 0,18 de passar de 0,6 %Ro; óleo expulso P10–P90 7,1–20,2 t/m². A
  cinética (ρ −0,64) e o fluxo de calor (ρ +0,39) controlam a transformação; o tornado concorda (25,4 a 56,6 % para a
  cinética de +1,3 a −1,3 kcal/mol, 27,3 a 53,3 % para o fluxo de calor) e mostra que COT, IH e permeabilidade não a
  movem. Todas as execuções expulsam óleo no reservatório (probabilidade de gás 0).
* **Calibração bayesiana**: os dados ILUSTRATIVOS foram feitos com o próprio fluxo de calor do modelo; com uma a priori
  de 0,6 a 1,4 vez ele, 70 passos dão uma a posteriori P10–P90 de 1,01–1,05 (P50 1,02) e baixam o desajuste de 0,34
  para 0,27. Adotar valores os escreve no modelo (β e a espessura erodida lidos de volta).
* **Cenários**: um cenário mais quente é mais quente e um mais frio é mais frio que a base; um cenário sem mudança dá
  os números da base.
* **Uma seção com migração** (multi-1D, duas execuções): o mapa de refletância de cada execução, a probabilidade de
  passar de 0,6 %Ro igual à fração das execuções em cada coluna, as acumulações de cada execução e o seu fluido.

## Por script

```python
m = prj.tempo_example()                                    # ILUSTRATIVO
m.suggest_risk(save=True)
r = m.uncertainty(n=40, method="lhs", seed=1)
for row in r.table():
    print(row["output"], row["p10"], row["p50"], row["p90"])
print(r.sensitivity("tr:Base Salt")[:3], r.exceedance("ro:Base Salt", 0.6), r.fluid())
t = m.tornado(outputs=["tr:Base Salt"])
c = m.calibrate_bayes(parameters=[{"key": "heat_flow", "dist": "uniform", "lo": 0.6, "hi": 1.4}], steps=300)
print(c.table(), c.misfit())
m.set_risk(scenarios=[{"name": "Quente", "values": {"heat_flow": 1.15}}])
print(m.scenarios().table())
m.risk_plot(r, "faixas.pdf", "risk_profiles")
```

## Limites e problemas comuns

* Cada execução é uma execução completa do modelo: centenas de execuções de um modelo 3D acoplado levam horas; amostre
  seções e modelos 3D coluna a coluna e deixe a execução acoplada para a base.
* Os parâmetros são independentes: correlações entre eles (por exemplo um passado mais quente e menos erosão) não são
  amostradas.
* A calibração trabalha em modelos 1D e nos parâmetros que mudam o soterramento, a temperatura e a pressão; a cadeia é
  curta por padrão — olhe o traço antes de confiar numa a posteriori.
* A composição do petróleo expulso vem da divisão do óleo e do gás das cinéticas, a mesma em todas as execuções: o
  risco de fluido acompanha as quantidades de óleo e gás, e o grau API quase não muda.
* Com poucas execuções os percentis e as correlações de postos são grosseiros; uma correlação de postos abaixo de cerca
  de 2/√n é ruído.

## Cobertura

COVERAGE PMI1 (distribuições sobre os parâmetros), PMI2 (estatística e risco dos resultados, mapas de risco, calibração
bayesiana), PMI3 (risco de fluido) e PMI4 (vários métodos de simulação e cenários sobre o mesmo modelo) — RockFace
Tempo 2.11.0.
