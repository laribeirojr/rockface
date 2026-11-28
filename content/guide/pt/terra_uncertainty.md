# RockFace Terra: quão segura é cada medida

## Para que serve

Todo número de uma sondagem tem um erro, e toda linha entre duas sondagens é uma suposição. Esta aba mostra os dois:

* o **intervalo de cada medida**: o N de cada SPT, a recuperação, as fraturas por metro e o RQD de cada manobra, e as
  fraturas por metro e a classe F de cada intervalo de rocha;
* a **faixa provável de cada contato**: onde a base de cada camada pode realmente estar;
* a **probabilidade de cada unidade** em cada ponto de uma seção geológica, em vez de um traço único: a unidade mais
  provável, quão segura ela é, e o P10, o P50 e o P90 de cada contato.

Os intervalos foram conferidos num terreno inventado cuja verdade é conhecida: os intervalos de 90 % contêm o valor
verdadeiro em cerca de 90 % das vezes.

## Antes de começar

Um terreno com sondagens: SPT e suas camadas para os intervalos, manobras com seus pedaços para a rocha, e uma seção
geológica (a aba **Seções**) para a probabilidade ao longo dela.

## Passo a passo

1. Abra a aba **Incerteza**. Em **Ajustes do terreno** escolha:
   * **Nível**: 80, 90, 95 ou 99 % (90 % por padrão);
   * **COV do SPT**: o erro do ensaio como coeficiente de variação (0,15 por padrão);
   * **Contato ±**: a precisão com que a profundidade descrita de um contato é conhecida (0,10 m por padrão);
   * **Contatos pela**: *as amostras* (o contato fica entre as amostras que o cercam), *o perfil* (a profundidade
     descrita ± a precisão) ou *automático* (as amostras onde houve SPT, o perfil abaixo);
   * **Tolerância da manobra**: o erro de leitura da manobra e do comprimento recuperado (2 cm por padrão);
   * **Realizações** da seção (200 por padrão).

   Clique em **Aplicar**. Os ajustes ficam guardados com o terreno.
2. **Sondagens**: escolha uma sondagem. Quatro tabelas mostram o SPT, as manobras, os intervalos de rocha e os
   contatos com seus intervalos. **Folha de intervalos…** grava uma folha (PDF ou DXF) com as barras do N, os
   intervalos do RQD e os contatos; **CSV dos intervalos…** grava as quatro tabelas.
3. **Seção**: escolha uma seção e clique em **Calcular**. A figura mostra a unidade mais provável em cada ponto, mais
   clara onde é menos segura, o P50 de cada contato como linha e o P10 e o P90 tracejados. Escolha uma unidade na
   lista ao lado para ver só a probabilidade dela.
4. **Folha de probabilidade…** grava a folha (A3, PDF ou DXF); **CSV da probabilidade…** grava, para cada ponto da
   malha, a probabilidade de cada unidade e a mais provável.

## Como funciona

* **SPT**: a contagem é arredondada a um golpe (±½) e o próprio ensaio erra por um fator log-normal com o COV
  escolhido. O impenetrável dá só um limite inferior; a penetração pelo peso próprio, um limite superior.
* **Fraturas por metro**: os pedaços da manobra menos um, como a contagem de um processo de Poisson, com o intervalo
  de Jeffreys. A **classe F** é lida nos dois extremos.
* **RQD**: o RQD esperado de uma rocha com as fraturas dos dois extremos desse intervalo, com a recuperação da
  manobra (simulado; numa manobra completa concorda com a fórmula de Priest e Hudson). O RQD medido numa manobra pode
  ficar fora: o intervalo é da rocha, não daquele testemunho.
* **Recuperação**: o comprimento recuperado e o da manobra, cada um ± a tolerância.
* **Contatos**: entre as amostras que os cercam (qualquer ponto entre elas, mais a precisão), ou a profundidade
  descrita ± a precisão.
* **A seção**: em cada sondagem o contato é sorteado na sua faixa; entre sondagens ele vagueia como uma ponte
  browniana cuja dispersão por metro é estimada a partir das próprias sondagens; sondagens projetadas levam o erro do
  seu afastamento. Os contatos nunca se cruzam. Cada realização atribui uma unidade a cada ponto da malha; a fração
  delas é a probabilidade. A mesma semente dá o mesmo resultado.

## Por script

```python
s = prj.terra_example()
s.set_uncertainty(level=0.90, spt_cov=0.15, contact_method="auto")
s.spt_intervals("SP-03")              # [{top_m, report, n, low, high, kind}]
s.run_intervals("SM-01")              # recuperação, fraturas por metro e RQD com seus intervalos
s.rock_interval_ranges("SM-01")       # fraturas por metro e classe F
s.contact_ranges("SP-03")             # [{upper, lower, depth, low, high, method}]
sec = s.sections()[0]["name"]
r = s.section_probability(sec)     # prob (unidades, distância, cota), best, p_best, quantiles
s.write_section_probability(sec, "probabilidade.pdf", unit="SR")
s.write_hole_intervals("SM-01", "SM-01_intervalos.pdf")
rf.terra_uncertainty.rate_interval(8, 1.5, 0.90)      # o intervalo de Jeffreys de 8 fraturas em 1,5 m
```

## Limites e problemas comuns

* Os intervalos dependem dos erros supostos. Ajuste o COV, a precisão e a tolerância aos da sua equipe e dos seus
  equipamentos.
* Entre sondagens distantes a seção é honestamente incerta. Uma faixa clara quer dizer *não sabemos*, não um erro.
* A dispersão entre sondagens é estimada das sondagens da seção; com só duas, usa um valor modesto. Informe a sua num
  script (`bridge=`).
* Uma unidade que falta em todas as sondagens de uma seção não aparece nela.

## Cobertura

Inovação TI1 do Terra — RockFace Terra 1.13.0.
