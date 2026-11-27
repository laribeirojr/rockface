# RockFace Terra: as calculadoras de hidrogeologia

## Para que serve

Os cálculos de campo e de escritório de uma investigação hidrogeológica ou ambiental, na aba **Calculadoras →
Hidrogeologia**: os **materiais** de um poço, a **purga** antes da amostragem, o **gradiente hidráulico** e o fluxo a
partir de dois ou três poços, os ensaios **Lefranc** e **slug**, o **teste de bombeamento** (Cooper–Jacob e Theis), a
**vazão** de um poço, o **teste escalonado**, a **interferência** entre poços, a distância entre **sepulturas e o
lençol freático**, a **infiltração por duplo anel**, o **nivelamento geométrico** e o ensaio de **percolação**.

## Antes de começar

Nada: as calculadoras usam os números digitados. Listas (tempos, rebaixamentos, níveis) são números separados por
espaços; poços e estações são grupos separados por espaços com os valores unidos por "/" (por exemplo `0/0/10 100/0/9`).

## Passo a passo

1. Abra **Calculadoras** e a subaba **Hidrogeologia**.
2. Preencha a caixa do cálculo; **Calcular** escreve a resposta abaixo. Um valor faltando ou impossível dá "?" ou o
   motivo.

## Opções

| Calculadora | Campos |
|---|---|
| Materiais do poço | Ø da perfuração e Ø externo do tubo (mm); comprimentos de pré-filtro, bentonita e calda (m) |
| Volume de purga | Ø interno do tubo (mm), profundidade do poço e da água (m), vazão da bomba (L/min), número de volumes |
| Gradiente hidráulico e fluxo | Poços x/y/carga; k (m/s) e porosidade efetiva para o fluxo de Darcy e a velocidade real |
| Ensaio Lefranc | Trecho ensaiado e Ø do furo (m); Q e H em carga constante, ou tempos, cargas e Ø do tubo em carga variável |
| Ensaio slug | Tempos (s), deslocamentos (m), raio do tubo, comprimento do filtro e raio da perfuração (m) |
| Teste de bombeamento | Tempos (s), rebaixamentos (m), Q (m³/h), distância r ao poço bombeado (m) |
| Vazão do poço | Um tambor (volume, tempo), um orifício livre (Ø, carga) ou o jato de um tubo horizontal cheio (Ø, x, y) |
| Teste escalonado | As vazões e os rebaixamentos das etapas |
| Interferência | Poços bombeados x/y/Q (m³/h), o ponto, T, S e o tempo de bombeamento (h) |
| Cemitério | Cota do terreno, profundidade do fundo da sepultura, profundidade do nível mais alto (m), k do solo (cm/s) |
| Duplo anel | Tempos (min) e níveis do anel interno (cm) |
| Nivelamento geométrico | Cota da RN, leituras ré/vante por estação, a cota conhecida do último ponto e a extensão (km) |
| Percolação | Tempos (min) e rebaixamentos (cm) |

## Como funciona

* **Materiais**: o volume anular π/4·(D² − d²)·L mais 10 % de perda; densidades 1,6 (areia do pré-filtro), 1,1
  (pellets de bentonita) e 1,8 t/m³ (calda); sacos de 25 kg.
* **Purga**: um volume do poço π·r²·h da coluna d'água; três volumes por padrão (purga por volumes do poço; siga o
  plano de amostragem do trabalho).
* **Gradiente**: com três poços, o plano pelas cargas, i = |∇h| e o azimute de −∇h; com dois, a diferença de carga
  sobre a distância. Fluxo de Darcy q = k·i; velocidade real v = q/nₑ.
* **Lefranc** (Hvorslev 1951): k = Q/(F·H) em carga constante; k = A·ln(H₁/H₂)/(F·Δt) em carga variável, com o fator
  de forma F = 2πL/ln(L/D + √(1 + (L/D)²)).
* **Slug** (Hvorslev 1951): T₀ pela reta de ln(h/h₀) no tempo; K = rc²·ln(Le/R)/(2·Le·T₀).
* **Teste de bombeamento**: Cooper & Jacob (1946) na segunda metade das leituras, T = 2,30Q/(4π·Δs), S = 2,25·T·t₀/r²,
  com o u da primeira leitura usada (válido para u < 0,05); Theis (1935) ajustado a todas as leituras por mínimos
  quadrados, W(u) = E₁(u).
* **Vazão**: tambor, Q = V/t; orifício, Q = Cd·A·√(2gh), Cd = 0,61; jato, Q = A·x·√(g/2y).
* **Teste escalonado** (Jacob 1947): s/Q = B + C·Q; perda no poço C·Q² e eficiência B·Q/s de cada etapa.
* **Interferência**: rebaixamentos de Cooper–Jacob de cada poço dentro do seu raio de influência R = 1,5·√(T·t/S),
  somados.
* **Cemitério**: Resolução CONAMA 335/2003, alterada pela 368/2006 — o fundo das sepulturas pelo menos 1,5 m acima do
  nível mais alto do lençol, 10 m onde o solo é mais permeável que 10⁻⁵ cm/s.
* **Duplo anel**: a taxa do anel interno em cada intervalo; a taxa final é a média das três últimas.
* **Nivelamento**: cotas por leituras de ré e vante; o erro de fechamento contra a cota conhecida, a tolerância
  12 mm·√k (k em km) e o erro distribuído em proporção às estações.
* **Percolação**: o tempo por centímetro das últimas leituras e o coeficiente de infiltração Ci = 490/(t + 2,5)
  L/m²·dia, um ajuste da curva da norma usado na literatura — **confira com a curva da NBR 17076** antes de usar num
  projeto.

## Por script

```python
rf.hydro.well_materials(150, 60, 5.0, 0.5, 0.3)
rf.hydro.purge(50, 6.0, 2.0, flow_l_min=2)
rf.hydro.gradient([(0, 0, 10.0), (100, 0, 9.0), (0, 100, 10.0)], k_m_s=1e-5, porosity=0.25)
rf.hydro.theis_fit(tempos_s, rebaixamentos_m, q_m3_s=0.0056, r_m=30)
rf.hydro.step_test([5, 10, 15, 20], [1.1, 2.4, 3.9, 5.6])
rf.hydro.grave_check(100, 2.0, 4.0, k_cm_s=1e-4)
rf.hydro.levelling(100.0, [("P1", 1.5, 1.2), ("P2", 1.4, 1.6)], closes_on_m=99.999, length_km=0.4)
```

## Limites e problemas comuns

* Cooper–Jacob vale só em tempos longos: confira u < 0,05 na resposta; senão use o resultado de Theis.
* As análises supõem aquífero confinado, homogêneo e infinito (Theis, Cooper–Jacob) ou solo uniforme em volta da
  cavidade (Lefranc, Hvorslev); aquíferos drenantes, livres ou limitados pedem métodos próprios.
* O coeficiente de percolação está marcado A CONFERIR: o ajuste não é o texto da norma.

## Cobertura

COVERAGE EF2 (materiais do poço), EF7 (purga), EF8 (gradiente e fluxo), EF10 (Lefranc e slug), EF11 (teste de
bombeamento), EF12 (vazão), EF13 (teste escalonado), EF14 (interferência), EF15 (cemitérios, CONAMA 335/2003), EF17
(duplo anel), EF18 (nivelamento), EF19 (percolação) — RockFace Terra 1.8.0.
