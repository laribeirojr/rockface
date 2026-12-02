# RockFace Tempo: termocronologia

## Para que serve

A vitrinita e as temperaturas do poço dizem quão quentes estão as rochas e o máximo que já estiveram. A apatita diz
**quando**: seus traços de fissão encurtam e somem entre cerca de 60 e 110 °C, e seu hélio escapa entre cerca de 40 e
80 °C. A aba **Termocronologia** prevê, pela própria história térmica do modelo, o que o laboratório deveria ter
medido em cada amostra e coloca isso ao lado do que ele mediu:

* **Traços de fissão em apatita** — a idade e os comprimentos dos traços projetados no eixo c, pelo modelo de
  apagamento de Ketcham et al. (2007), com a cinética dos grãos dada pelo Dpar.
* **(U-Th)/He em apatita** — a idade de cada grão a partir do seu raio, U e Th, com a difusão do hélio do modelo de
  dano por radiação RDAAM (Flowers et al. 2009) ou da apatita de Durango (Farley 2000).
* **Calibração** — as idades e comprimentos entram na tabela de calibração térmica, de modo que o fluxo de calor é
  ajustado a eles (sozinhos ou com temperaturas e refletâncias) e a calibração bayesiana os usa.

## Antes de começar

* Um **modelo 1D num poço** que roda (*RockFace Tempo: temperatura e maturação*).
* **Amostras desse poço com profundidade** e, em **Análises** de uma descrição (*Análises e pedidos de análise*):
  * **Traços de fissão em apatita** — idade central e seu 1σ (Ma), o comprimento médio projetado no eixo c (MTL) e
    seu desvio-padrão, Dpar (µm, HNO₃ 5,5 M), os números de grãos e de comprimentos, e os próprios comprimentos na
    tabela (µm, projetados no eixo c);
  * **(U-Th)/He em apatita** — uma linha por grão: nome, idade corrigida da ejeção α e seu 1σ (Ma), U e Th (ppm) ou
    eU, o raio da esfera equivalente (µm) e o Ft (calculado quando vazio).
* Ainda sem análises? **Bacia ILUSTRATIVA** na barra de ferramentas e depois **Análises ILUSTRATIVAS** nesta aba:
  cinco amostras inventadas do poço ILLUSTRATIVE-T1, cada uma com uma análise AFT (100 comprimentos) e três grãos de
  He.

## Passo a passo

1. Aba **Termocronologia**, **Modelo**: um modelo 1D num poço. A tabela lista as amostras pela profundidade: TVDSS, a
   idade da rocha no modelo, a maior temperatura da sua célula, a idade AFT, o MTL e a idade He média ao lado das do
   modelo. A tabela de baixo lista os grãos de He com eU, raio, Ft, a idade e a idade do modelo.
2. **Como o modelo lê os grãos**: deixe **Idade de proveniência** vazia se os grãos chegaram sem traços nem hélio
   (zerados), ou informe uma idade (Ma) para mantê-los na temperatura da deposição desde então — um substituto simples
   da sua história detrítica. **Difusão do hélio**: RDAAM ou apatita de Durango. **Aplicar**.
3. O texto abaixo dá o desajuste por tipo (diferença média, RMS e χ²) e as verificações: uma idade mais antiga que
   sua rocha quando os grãos são tomados como zerados, uma idade a mais de 2σ do modelo.
4. **Usar na calibração** grava as linhas (idades AFT, MTL, uma linha por grão de He) na tabela de calibração;
   gravadas de novo, substituem as anteriores e as demais linhas ficam. **Ajustar o fluxo de calor** as grava e ajusta
   o fator do fluxo de calor à tabela inteira (salvo). A tabela também é usada por **Temperatura e maturação →
   Calibrar** e **Incerteza e risco → Calibração**.
5. Os gráficos: **Termocronologia segundo a profundidade**, **Comprimentos de traços de uma amostra**, **Uma amostra
   pelas zonas de apagamento** e **Idades He segundo eU** (escolha a amostra ao lado). **CSV…** grava as duas tabelas.

## Como funciona

* **Apagamento.** O comprimento reduzido r = l/l0 da apatita mais resistente depois de t segundos a T kelvin segue o
  ajuste curvilíneo em leque de Ketcham et al. (2007) aos comprimentos projetados no eixo c: (1/r − 1)^α = C0 +
  C1·(ln t − C2)/(ln(1/T) − C3), com C0 = 0,39528, C1 = 0,01073, C2 = −65,12969, C3 = −7,91715 e α = 0,04672. A
  apatita da amostra apaga mais depressa: r = ((r_mr − r_mr0)/(1 − r_mr0))^κ, κ = 1,04 − r_mr0, r_mr0 =
  0,84·((4,58 − Dpar)/2,98)^0,21 (0,83 sem Dpar).
* **Uma história.** A história térmica da célula da amostra é cortada em passos de no máximo 1 °C. Os traços nascidos
  em cada passo são apagados passo a passo: a cada nova temperatura acha-se o tempo que daria o comprimento atual (o
  tempo equivalente) e soma-se a duração do passo.
* **Idade e comprimentos.** O comprimento de cada população dá uma densidade de traços (1,600·r − 0,600 acima de
  r = 0,765, 9,205·r² − 9,157·r + 2,269 abaixo; Ketcham et al. 2000); a idade é a soma de densidade × duração
  dividida por 0,893, a densidade do padrão de idade. A distribuição de comprimentos soma uma curva normal por
  população em torno de r·l0 (l0 = 16,10 + 0,205·Dpar µm, Carlson et al. 1999, ou 16,62 µm), com espalhamento
  σ = 0,00615·l² − 0,177194·l + 1,829975 µm, sem traços menores que 7,31 µm.
* **Hélio.** O hélio feito pelo U e pelo Th se difunde para fora de uma esfera do raio do grão: 60 cascas de mesma
  espessura, implícito no tempo, a superfície a zero. RDAAM: D/a² = (D0L/a²)·e^(−EL/RT) / ((ψ·e + ω·e³)·e^(Etrap/RT)
  + 1) com ln(D0L/a²) = 9,733 s⁻¹ para 60 µm, EL = 122,3 e Etrap = 34 kJ/mol, ψ = 10⁻¹³ cm², ω = 10⁻²² cm⁶
  (conjunto de parâmetros 2 de Flowers et al. 2009), e o dano do decaimento α contado como traços de fissão e apagado
  como eles (r_mr0 = 0,83). Apatita de Durango: Ea = 138 kJ/mol, D0 = 10^1,5 cm²/s (Farley 2000). A idade do modelo
  é comparada com a idade medida corrigida da ejeção α; o Ft de uma esfera (Farley et al. 1996) quando o laboratório
  não deu. eU = U + 0,235·Th.
* **Linhas de calibração.** Idade AFT com seu 1σ (senão 10 %), MTL com o erro-padrão da média (DP/√n, ao menos
  0,15 µm; senão 0,2 µm), cada grão de He com seu 1σ (senão 10 %).

## O que foi verificado

* **A equação de apagamento contra um ajuste independente**: o modelo de 2007 e o ajuste de Ketcham et al. (1999)
  para a apatita resistente B2 dão r = 0,910 e 0,909 após 1 hora a 300 °C, 0,841 e 0,848 após 10 Ma a 100 °C, 0,941 e
  0,934 após 100 Ma a 20 °C; o tempo equivalente devolve o comprimento de onde veio.
* **Traços de fissão**: resfriada rápido há 100 Ma e mantida a 20 °C, idade 98,2 Ma, MTL 15,35 µm, espalhamento
  0,58 µm; após 90 Ma a 75 °C, 62,3 Ma, 12,91 µm e 1,30 µm; resfriando a 10 °C/Ma o sistema fecha a 103 °C.
* **Hélio**: um grão de 60 µm resfriando a 10 °C/Ma desde 120 °C fecha a 70,5 °C com a cinética de Durango (70 °C em
  Farley 2000 e em Flowers et al. 2009); com o RDAAM, 58,5 °C com 28 ppm de eU e 63,1 °C com 150 ppm (Flowers et al.
  informam 62 °C com 28 ppm no programa deles: uma diferença de cerca de 3,5 °C que não resolvemos). Após 90 Ma a
  60 °C, idades RDAAM de 9,0, 27,2 e 81,1 Ma com 5, 28 e 150 ppm de eU (a tendência do dano por radiação), Durango
  18,2 Ma qualquer que seja o eU. Um grão mantido frio guarda todo o seu hélio (49,9 de 50 Ma); Ft = 0,63 para uma
  esfera de 40 µm; uma idade devolve exatamente o seu hélio.
* **Análises ILUSTRATIVAS** (a própria história do modelo, proveniência a 180 Ma): as idades AFT do modelo caem de
  178,7 Ma a 2450 m para 147,5 Ma a 3940 m (80,5 °C hoje), o MTL de 15,36 para 13,78 µm; um grão de He de 12 ppm de eU
  a 3700 m tem 62 Ma enquanto os outros ficam perto de 160–175 Ma. Com o espalhamento sorteado: MTL dentro de 0,10 µm
  RMS, χ² 1,36 para as idades AFT e 0,68 para as idades He; uma idade AFT a 2,2σ é apontada.
* **O fluxo de calor só pela termocronologia**: deslocado para 0,8 do do modelo, as idades e comprimentos AFT o trazem
  de volta a 0,996, os grãos de He a 1,001, os dois juntos a 1,001.

## Por script

```python
m = prj.tempo_example()                                    # ILUSTRATIVO
m.example_thermochronology()                               # análises ILUSTRATIVAS do seu poço
print(m.thermochron_settings())                            # idade de proveniência, modelo do hélio
for s in m.thermochronology():
    print(s["name"], s["tvdss"], s["aft"]["age"], s["aft"]["mtl"], [g["age"] for g in s["grains"]])
c = m.compare_thermochronology()
print(c.rows(), c.misfit(), c.checks())
m.set_thermochron(he_model="farley2000")                   # ou source_age_ma=None para grãos zerados
print(m.fit_thermochronology())                            # as linhas na tabela, o fluxo de calor ajustado
m.thermochron_plot(c, "eu.pdf", "tc_eu", sample="ILL-T1-TC-04")

import rockface.api as rf
import numpy as np
r = rf.tempo.thermochron.aft(np.array([20.0, 0.0]), np.array([200.0, 0.0]), dpar=2.0)
print(r["age_ma"], r["mtl_um"])
print(rf.tempo.thermochron.ahe(np.array([12.0, 0.0]), np.array([120.0, 0.0]), 60.0, 28.0)["age_ma"])
```

## Limites e problemas comuns

* **Grãos detríticos.** Os sedimentos trazem a história da sua área-fonte. Grãos zerados (sem idade de proveniência)
  não podem ser mais antigos que a rocha; uma amostra com idades mais antigas que a rocha é apontada, e então uma
  idade de proveniência substitui a história da fonte — uma só temperatura constante, não uma mistura detrítica real.
  Amostras parcialmente zeradas, com grãos de várias fontes, ajustam-se melhor grão a grão.
* **Uma só população cinética.** O Dpar define a cinética da amostra inteira; uma amostra com grãos de composições
  muito diferentes deve ser separada.
* **RDAAM** reproduz a tendência do dano, mas nosso fechamento para 28 ppm fica cerca de 3,5 °C abaixo do valor
  publicado; para histórias frias bem datadas, a opção Durango é a comparação mais conservadora.
* **Comprimentos** são projetados no eixo c. Comprimentos medidos sem o ângulo com o eixo c não são comparáveis.
* **Hélio** de uma esfera: grãos quebrados, zonação de U e Th e implantação a partir dos vizinhos não são modelados.
* Cada execução da calibração roda os modelos de todas as linhas: uma tabela com muitos grãos de He deixa o ajuste
  mais lento (segundos por execução).

## Cobertura

COVERAGE TMI2 (termocronologia: idades e comprimentos de traços de fissão e idades (U-Th)/He em apatita calculados
pela história térmica do modelo e comparados com os dados medidos) — a segunda das inovações do RockFace Tempo, 2.13.0.
