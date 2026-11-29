# RockFace Terra: sondagens rotativas e mistas

## Para que serve

Registrar a parte em rocha de uma sondagem: os **intervalos de execução** que a tornam SP, SM ou SR, as **manobras**
com a recuperação e o RQD, os **trechos de classificação** com o fraturamento, o IQR e as classes de alteração e
coerência, as **descontinuidades**, as **fotografias das caixas de testemunho** e o **ensaio de perda d'água**
(Lugeon); depois imprimir o boletim SR ou SM com tudo isso ao lado do SPT.

## Antes de começar

Uma sondagem numa obra (veja *RockFace Terra: obras, furos, camadas e níveis d'água*). Uma sondagem SPT que chegou ao
impenetrável pode seguir em rocha: a revisão da aba **SPT e boletim** pergunta isso.

## Passo a passo

1. Escolha a sondagem e abra a aba **Rocha**. Para seguir a partir de um impenetrável ao SPT, clique em **Seguir em
   rocha…** e informe a profundidade final: a execução passa a percussão e depois rotativa, e a sondagem vira SM.
2. **Manobras**: digite os intervalos de execução (percussion, wash, rotary, destructive, auger) e uma linha por
   manobra — de, até, comprimento recuperado, as peças em centímetros, o diâmetro e a caixa. A recuperação, a sua
   classe R1–R3 e o RQD aparecem enquanto você digita. **Salvar intervalos e manobras**.
3. **Classificação**: uma linha por trecho homogêneo de pelo menos 0,5 m, com as fraturas contadas (e se foram todas
   ou só as naturais). Fraturas por metro, F, IQR e Q são calculados; a coluna *A/C sugeridos* propõe uma alteração e
   uma coerência — **Usar as sugestões onde faltarem** as copia, e você as corrige antes de **Salvar a
   classificação**.
4. **Descontinuidades**: profundidade, tipo, mergulho, direção de mergulho (testemunhos orientados), paredes D1–D5,
   preenchimento e sua espessura, superfície. A classe do mergulho H, SH, I ou SV é escrita para você.
5. **Caixas**: acrescente uma fotografia por caixa com o seu intervalo; **Fotografias em PDF…** imprime quatro por
   folha.
   **Ler as fotos (IA)…** lê nas fotografias a recuperação, os pedaços, o RQD e as fraturas das manobras, para você
   aceitar (veja *IA nas caixas de testemunho, nas imagens de furo e nos perfis escaneados*).
6. **Perda d'água (Lugeon)**: a profundidade do obturador, o fundo do trecho ensaiado, a altura do manômetro e o nível
   d'água; depois a pressão no manômetro e a vazão de cada estágio. **Calcular** dá as cargas efetivas, as perdas
   específicas, os valores em Lugeon, o comportamento dos estágios, o valor adotado, o K e a classe H1–H5;
   **Salvar o ensaio**.
7. Na aba **SPT e boletim**, **Boletim em PDF…** ou **Boletim em DXF…** passa a desenhar também as colunas da
   rotativa.

## Opções

| Campo | O que muda |
|---|---|
| Contadas | Todas as fraturas, ou só as naturais (registrado com o trecho) |
| Tabela de F | A folha-padrão (F1 0–1, F2 2–5, F3 6–10, F4 11–20, F5 > 20 por metro) ou as tabelas de Camargo 1978, Silva 1977 e IPT 1997 (por script) |
| Fonte de uma descontinuidade | core (a descrição) ou televiewer (veja *RockFace Terra: o imageamento de furo*) |

## Como funciona

* **Recuperação** = recuperado ÷ perfurado; R1 acima de 95 %, R2 de 75 a 95 %, R3 abaixo de 75 %. Abaixo de 75 % não
  se calculam IQR nem fraturamento (ABGE 109).
* **RQD** (Deere 1964) = as peças de pelo menos 10 cm ÷ a manobra; **IQR** = as mesmas peças ÷ o trecho de
  classificação, as manobras que o cruzam contadas pela sobreposição; Q1 90–100, Q2 75–89, Q3 50–74, Q4 25–49,
  Q5 0–24.
* **Fraturamento** = fraturas ÷ comprimento, arredondado, em trechos de pelo menos 0,5 m.
* **Classes sugeridas**: boa recuperação, IQR ≥ 75 e até 5 fraturas por metro → A1/C1; IQR ≥ 50 e até 10 → A2/C2;
  nos outros casos, ou com recuperação abaixo de 75 %, A3/C3. São só sugestões.
* **Classes do mergulho**: H abaixo de 10°, SH de 10 a 20°, I de 20 a 70°, SV a partir de 70° (tabela editável).
* **Furos inclinados**: cotas por profundidade × cos(inclinação); o boletim anota a inclinação e o rumo; α e β de um
  testemunho orientado dão o mergulho e a direção verdadeiros.
* **Lugeon** (ABGE 108): Ce = H/10 + manômetro − perdas; PE = (Q/L)/Ce; 1 Lugeon = PE × 10; K ≈ 1,3·10⁻⁵ cm/s por
  Lugeon; H1 abaixo de 0,1, H2 até 1, H3 até 5, H4 até 10, H5 acima. Comportamentos segundo Houlsby (1976): laminar,
  turbulento, dilatação, lavagem, colmatação.

## Por script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.continue_in_rock("SP-04", 18.0)                          # "SM"
s.set_runs("SM-02", [{"top_m": 15.1, "base_m": 16.6, "recovered_m": 1.4, "pieces_cm": [12, 30, 8, 45, 25]}])
s.runs("SM-02")[0]["rqd"]
s.set_rock_intervals("SM-02", [{"top_m": 15.1, "base_m": 18.3, "fractures": 47, "alteration": "A3", "coherence": "C3"}])
s.rock_classes("SM-02")                                     # recuperação, per_m, f, iqr, q, sugestões
s.set_lugeon("SM-02", 18.0, 21.0, [(1, 2), (3, 6), (6, 12), (3, 6), (1, 2)], water_depth_m=0.5)
rf.rqd(1.5, 1.45, [12, 8, 30, 25, 9, 40, 21]); rf.lugeon([(1, 2), (3, 6), (6, 12), (3, 6), (1, 2)], 3.0, 10.0)
```

## Limites e problemas comuns

* As perdas de carga de um estágio do Lugeon são digitadas (medidas ou estimadas); o RockFace não as estima.
* Uma peça de 9,9 cm não conta no RQD e uma de 10 cm conta: digite os comprimentos como medidos.

## Cobertura

COVERAGE E8 (o código do furo pelos intervalos de execução), E9 (recuperação, RQD, fraturamento e IQR, com rateio das
manobras), E10 (as classes da ABGE 109 sugeridas), E11 (descontinuidades), E13 (furos inclinados), E14 (fotografias
das caixas), E15 (seguir em rocha depois do impenetrável), E19 (o boletim SR e SM em PDF e DXF), EF4 (RQD, IQR e
recuperação), EF16 (Lugeon) — RockFace Terra 1.7.0.
